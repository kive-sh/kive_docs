---
title: Debugging deployment issues
---
<!--
Copyright 2025 Kiruba Sankar Swaminathan. All rights reserved.
This documentation is not open source. It is published at https://kive.sh.
Documentation source is not covered by the public-domain dedication.
-->


Structured checklist for **`kive deploy`** failures, skipped jobs, partial rollouts, and worker sync problems. Start with **dry-run** and **cat** commands before SSHing to workers.

---

## Quick diagnostic flow

```text
1. kive deploy --dry-run          # would deploy run? which jobs?
2. kive cat deployments [--jobs J]     # per-allocation rollout state
2b. kive cat deploy-history [--jobs J] # last overall deploys + per-job failed/skipped
3. kive cat allocations [--jobs J]
4. kive cat jobs                  # deployment_order (priority, seq), disabled flag
5. kive build && kive deploy     # refresh plan hashes after workspace edit
6. Worker: /opt/kive/<bucket_id>/worker.json, jobs/<job>/logs/
```

```bash
kive info
kive deploy --dry-run
kive cat deployments --jobs api
kive cat deploy-history --jobs api --limit 10
kive cat allocations --jobs api
kive cat kv --jobs api
```

---

## Dry-run first

```bash
kive deploy --dry-run
kive deploy --dry-run --jobs api,vault
kive deploy --dry-run --force  # preview forced restart
```

Dry-run **stages** locally and refreshes plan hashes; it does **not** change workers or commit hash promotion. It may not simulate **stop** of removed/disabled allocations (see [deploy.md](/reference/cli/deploy)).

Per allocation, dry-run prints the planned action:

| Action | Meaning |
|--------|---------|
| **start** | First deploy on this worker (`applied_hash` empty) |
| **restart** | Full recreate — default policy **`always`**, or **`reload`** + **`restart_globs`** match |
| **reload** | Soft apply — **`restart_policy: reload`** and no glob match |
| **sync** | Rsync + promote only (**`restart_policy: never`**) |
| **skip** | Already promoted |

When **`restart_globs`** forces a restart, the line includes **`matched=`** with the changed paths (for example `matched=Makefile,bin/app`).

Interpret output:

| Message | Meaning |
|---------|---------|
| `deployment required` | At least one job needs rollout |
| `no deployment required` | All active allocations promoted (hashes + versions match) |
| `deploy required` per job | That job will stage/rsync and run lifecycle (or **`sync`** when policy is **`never`**) |
| `skip` / `already promoted` | **`JobNeedsRollout`** false for that job |

---

## Overall deploy history

When a deploy fails or skips jobs at the plan level, **`kive cat deploy-history`** shows each recorded run’s status and a compact per-job outcome column (`deployed`, `skipped`, `failed`, `aborted`). Filter with **`--jobs`** to see only deploys that touched those jobs. See [info.md](/reference/cli/info#kive-cat-deploy-history).

```bash
kive cat deploy-history --limit 20
kive cat deploy-history --jobs api,vault
```

---

## Read allocation hash state

```bash
kive cat deployments
kive cat deployments --jobs api --active
kive cat deployments --workers 10.0.0.1
```

| Rollout | Meaning | Typical action |
|---------|---------|----------------|
| `new` | Never promoted | First deploy → **start** |
| `restart` | Pending content or version differs from promoted | Lifecycle on deploy — **`make restart`** (default **`always`**), **`make reload`** (**`reload`** policy), or **sync only** (**`never`**) |
| `promoted` | In sync | Skipped unless **`--force`** |
| `health_failed` | Post-batch health failed or cancelled after promote | Fix health, then **`kive deploy`** (retries without **`--force`**) |
| `disabled` | Allocation disabled; stopped; catalog current | Re-enable via [disable and drain](/guides/disable-and-drain) |
| `disabled_restart` | Disabled; catalog has pending content/version | Deploy updates plan; still no restart until active |
| `removed` | Soft-deleted allocation | **`deploy`** then **`gc`** |

Columns **`applied_version`** / **`version`**: version-only rollout when hashes match but versions differ.

---

## Common symptoms

### `deploy: skip job "..." (deploy complete on all allocations)`

| Cause | Fix |
|-------|-----|
| No workspace change since last successful deploy (rollout + post_deploy) | Expected; edit job or use **`--force`** |
| Version bump without content change | **`build`** sets **`version`**; deploy should restart — check **`cat deployments`** for version mismatch |
| TLS cert expired or expiring soon | **`kive cat certs`** — **CA expired** fails **`kive build`**; **CA expiring** warns on stderr; **leaf** certs auto-renew on build — then **`kive deploy`** — [certs.md](/reference/certs#ca-expiry-warning-vs-error) |
| Job fully **disabled** | No active allocations; enable or use **`--jobs`** on active jobs only |

### Job not in deploy wave at all

```bash
kive cat jobs                    # job exists? deployment_order (priority, seq)?
kive cat allocations --jobs J    # any active rows?
```

| Cause | Fix |
|-------|-----|
| No matching workers | Fix **`selectors`** vs **`worker_labels`**; check **`workers.conf`** |
| Job filtered out | **`deploy --jobs`** list omits it |
| Lower **`deployment_seq`** jobs failing | Fix earlier wave; deploy processes seq 0 first |
| **`pre_deploy`** failed | Check hook logs; job skipped from staging this run |

### `pre_deploy` / `post_deploy` / hook failure

Hooks run on the **CLI host** (Python/Bun). Failures return **`deploy failed`** with the job name.

```bash
kive cat hooks --jobs api
kive hooks hook_migrate api --verbose   # reproduce cli event
```

| Event | On failure |
|-------|------------|
| **`pre_deploy`** | **Stops the deploy run** — fix hook and re-run **`kive deploy`** |
| **`post_deploy`** | **Stops the deploy run**; promotions already completed are kept — fix hook and re-run **`kive deploy`** |
| **`after_allocation_started`** / **`after_allocation_restarted`** / **`after_allocation_stopped`** | Blocks **promote** (and reconcile **cleanup** for stop) for that batch; worker may already have restarted/stopped — fix hook and retry |
| **`job_control`** | Entire job deploy path fails |

KV written during hooks commits with deploy on success; rolls back if deploy aborts before commit.

### SSH / rsync errors

```bash
# From kive host
ssh -i secrets/worker.key agent@10.0.0.1 true
```

| Symptom | Check |
|---------|--------|
| Connection refused / timeout | Firewall, worker down, wrong IP |
| Permission denied | **`secrets/worker.key`** authorized on worker |
| rsync / sudo errors | **`kive.conf`**: `ssh.use_sudo`, `ssh.user`; worker needs **`rsync`**, **`make`**, **`python3`**, **`timeout`** |
| Host prerequisites | CLI needs **`bash`**, **`ssh`**, **`rsync`**, **`python3`** (and **`bun`** / **`ruby`** if those hook languages exist) |

Deploy logs **`deploy: removed worker X unreachable, assuming dead`** for off-catalog removed allocations — usually safe to ignore.

### `health check failed`

```bash
kive health_check --jobs api --wait --verbose
```

| Cause | Fix |
|-------|-----|
| Probe not ready yet | Increase wait; fix startup order / **`deployment_seq`** |
| Command health failed | Fix script; then **`deploy`** or **`deploy --force`** |
| Already unhealthy; deploy pre-health blocks rollout | **`kive deploy --force --jobs <job>`** (skips pre-batch; post-health still required), or **`kive job stop <job> --forget`** then **`kive deploy --jobs <job>`** for a clean start. |
| Wrong port in manifest | **`kive cat ports --jobs api`** |
| Which worker listens where | **`kive cat ports --listeners --jobs api`** |

### `worker.json` / `generation` mismatch (`kive job` only)

```bash
kive job status api    # fails sync check
kive deploy            # refreshes worker.json on a clean run
```

Deploy does not require this check; **`kive job`** does. Cancelled or partial deploys revert catalog **`generation`** so they should not leave this mismatch; remaining causes include rsync failure mid-metadata sync, a wiped worker, or a catalog restored from backup.

### Partial deploy (some jobs succeeded, others failed)

Deploy **commits** successful jobs. Failed jobs may have **partial per-batch promote** (earlier batches that passed post-health stay promoted; the in-flight batch is **`health_failed`**).

```bash
kive cat deployments        # promoted vs restart per allocation
kive deploy            # retries rollout, post_deploy hooks, or skips jobs without hooks
```

Fix the failing job, re-run **`kive deploy`** — fully complete jobs are skipped.

### Template / KV errors during stage

```bash
kive cat kv --jobs api
kive cat kv get vars/job/api mykey
```

| Error | Fix |
|-------|-----|
| `get` / `getSecret` missing key | Run hook that writes KV (**`post_build`**, **`pre_deploy`**) or **`kive hooks`** |
| Template panic | Allowed namespaces only — see [templates.md](/reference/templates) |

### Disabled / re-enable surprises

| Symptom | Fix |
|---------|-----|
| Job stopped after disable | Expected; see [disable and drain](/guides/disable-and-drain) |
| Re-enabled job not starting | Run **`kive build`** after clearing **`disabled.conf`**, then **`deploy`** |
| KV missing on disabled job | Should be retained; if gone, check whether allocations were **removed** not disabled |
| **`cat kv --jobs J`** empty | Job may be fully **removed** (no non-removed allocations) |

### Removed allocation / GC

```bash
kive build && kive deploy && kive gc
kive cat allocations --jobs api
```

Removed rows: hash cleared on deploy; worker **`jobs/<job>/`** tree deleted on **gc**. See [gc.md](/reference/cli/gc). Deploying after deleting **`workspace/jobs/<job>/`** skips **`after_allocation_stopped`** (no `job.conf` left) and still stops the allocation.

---

## Worker-side inspection

Paths on worker (replace **`<bucket_id>`** from **`kive info`**):

```text
/opt/kive/<bucket_id>/worker.json
/opt/kive/<bucket_id>/jobs.json
/opt/kive/<bucket_id>/jobs/<job>/Makefile
/opt/kive/<bucket_id>/jobs/<job>/data/
/opt/kive/<bucket_id>/jobs/<job>/logs/
/opt/kive/<bucket_id>/bin/runner.py
```

```bash
kive run_command "cat /opt/kive/<bucket_id>/worker.json" --workers 10.0.0.1
kive run_command "ls -la /opt/kive/<bucket_id>/jobs/api/" --workers 10.0.0.1
```

Compare **`generation`** in **`worker.json`** with **`kive info`**.

---

## Staging directory (kive host)

During deploy, inspect rendered trees before rsync:

```text
tmp/workers/<worker_ip>/jobs/<job>/
tmp/workers/<worker_ip>/worker.json
```

If deploy fails mid-run, this directory is removed when the command exits.

---

## Logging

Structured bucket logs: **`logs/<worker_ip>.log`**, **`logs/kive.log`**, and per-invocation **`logs/runs/<run_id>/`**.

```bash
kive logs show --worker 10.48.200.3 --job postgres --format human
kive logs show --event deploy_skip --format human
```

Full reference (formats, terminal output, flags): [logging](/reference/observability/logging).

---

## Command reference for debugging

| Goal | Command |
|------|---------|
| Bucket summary | `kive info` |
| Plan deploy | `kive deploy --dry-run` |
| Hash / version state | `kive cat deployments` |
| Allocation flags | `kive cat allocations` |
| Deploy order | `kive cat jobs` |
| KV for templates/hooks | `kive cat kv --jobs <job>` |
| Ports | `kive cat ports --jobs <job>` |
| Listener endpoints | `kive cat ports --listeners [--jobs <job>]` |
| Reproduce hook | `kive hooks <cmd> [job] --verbose` |
| Filter bucket logs | `kive logs show --worker <ip> --job <job> --format human` |
| Health only | `kive health_check --jobs <job> --wait --verbose` |
| Force reroll (skips pre-batch health; post-batch keeps) | `kive deploy --force --jobs <job>` |
| Unhealthy stop + redeploy | `kive job stop <job> --forget` then `kive deploy --jobs <job>` |
| Config-only push (no lifecycle) | Set **`restart_policy: never`** in manifest, or use **`restart_policy: reload`** for soft apply |

---

## Escalation checklist

1. **`kive build`** succeeded after last workspace edit?
2. **`kive cat deployments`**: expected rollout state per worker?
3. **`kive deploy --dry-run`**: job listed as required?
4. **`deployment_seq`**: blocked by an earlier job?
5. **`disabled.conf`**: unintended drain?
6. **`pre_deploy`** / **`post_deploy`** logs clean?
7. Worker prerequisites and SSH from CLI host?
8. Health probes passing with **`--wait`**?

---

## Related

- [deploy.md](/reference/cli/deploy) — pipeline and failure table
- [Applying changes on workers](/reference/cli/deploy#applying-changes-on-workers) — **`restart_policy`**, **`restart_globs`**, dry-run actions
- [disable and drain](/guides/disable-and-drain) — disable and re-enable
- [rolling-deploy](/guides/rolling-deploy) — **`max_concurrent_restarts`**
- [health-check.md](/reference/cli/health-check)
- [hook-api.md](/reference/hook-api) — hook debugging
- [day-2-ops.md](/guides/day-2-ops) — operations checklist
