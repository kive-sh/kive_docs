---
title: "Tutorial: Day-2 operations"
---
<!--
Copyright 2025 Kiruba Sankar Swaminathan. All rights reserved.
This documentation is not open source. It is published at https://kive.sh.
Documentation source is not covered by the public-domain dedication.
-->


After the [tutorial](/start/) (chapters 1–8) or [first deploy](/start/02-first-deploy), use these patterns for everyday cluster operations. Assumes a working bucket with deployed jobs.

---

## Operate a server-managed bucket

Keep `kive.conf`, `workspace/`, and `templates/` in a local Git repository.
The server treats them as read-only except for `kive push` and source rollback;
its UI owns bucket metadata, SSH credentials, host trust, logs, and
runtime/catalog state.

**UI can:** create/delete buckets, upload SSH key, trust workers, init/upgrade,
build/deploy/health/gc, run_command, hooks, job control (including
stop `--forget`), worker facts/uptime/sysstat, Activity cancel, and read-only
catalog/source views.

**UI cannot:** edit `kive.conf` / `workspace/` / `templates/` / `workers.conf` /
`disabled.conf`, or regenerate workers with `facts --generate-workers` — do those
locally and push.

Bootstrap:

1. Create the bucket in the server UI and note its id (6-char `[0-9a-z]`).
2. Upload the worker SSH private key in Settings.
3. In the local bucket, run `kive init`, edit and commit source, then run
   `kive build`.
4. Push with `kive push` (reads `push.conf` `server` + `bucket_id`; server-side build). Add
   `--server-deploy` to build and deploy in the same run, or deploy from the UI.
5. If you did not use `--server-deploy`, run worker trust in the UI (as needed),
   then deploy.

The push CLI always requests a server build. Deploy is optional via
`--server-deploy` or a separate UI/API deploy. Later source updates use the same
local build → push flow. See [CLI and server workflows](/guides/cli-and-server-workflows).
Direct config, worker, disabled-file, and job source edits are intentionally
unavailable in the UI.

For SSH private-key rotation, upload the replacement key in Settings, verify
worker probes, and remove old access from the workers. Use **Trust (force)** only
when verified worker host keys changed; private-key rotation alone does not
change `known_hosts`.

For a kive upgrade, update the server binary, run **Init / upgrade** in Settings,
build the local source with a compatible client, then push and deploy. Bundle
compatibility uses the bundle-format version; Git hashes in `kive info` and push
logs are diagnostic.

Recovery rules:

- Validation or extraction failure leaves/restores the previous source.
- Build failure keeps the new source. Inspect Activity or
  `logs/runs/<run-id>/kive.log`, fix locally, build, and push again.
- A successful push still requires an explicit deploy.
- Server-owned `data/` (including `data/.ssh/known_hosts`), `logs/`, `secrets/`, and `bucket.json` survive
  source replacement. Optional `promotion.conf` and `webhook.conf` are user-owned
  and replaced when present in a push. Env-layer promote (soak / force):
  [bucket promotion](/guides/bucket-promotion/). Failure notify:
  [failure webhooks](/guides/failure-webhooks/).

Example `webhook.conf` (bucket root, then push):

```text
# webhook.conf
webhook {
  url("https://hooks.example/kive/prod");
  events("run.failed");
};
```

See [kive push](/reference/cli/push) and
[kive server](/reference/cli/server).

---

## Inspect catalog state

Quick summary:

```bash
kive info
```

Detailed tables:

```bash
kive cat workers
kive cat jobs
kive cat allocations
kive cat hooks
kive cat ports
kive cat ports --listeners
kive cat certs
kive cat kv
```

Filter allocations:

```bash
kive cat allocations --jobs api,worker
kive cat allocations --workers 10.0.0.1
kive cat ports --listeners --jobs api
```

Check TLS expiry (CA + job leaf certs). CA **`expired`** blocks **`kive build`**; **`expiring`** prints a stderr warning:

```bash
kive cat certs
kive cat certs --jobs api,postgres
kive certs rotate-ca status
```

The bucket signing CA is not auto-renewed at build time. When **`status`** is **`expiring`** or **`expired`**, plan **`kive certs rotate-ca`** (`prepare` → build → deploy → `activate` → build → deploy → `cleanup`). If the CA is already expired, run **`prepare`** and **`activate`** back to back before the next build. See [CA expiry](/reference/certs#ca-expiry-warning-vs-error) and [CLI certs](/reference/cli/certs).

Read one KV key:

```bash
kive cat kv get kive/job/api job_name
```

---

## Manual job control

`kive job` runs Makefile targets (or **`job_control`** commands) on **active** deployed allocations only — disabled jobs, workers, or allocations from **`disabled.conf`** are skipped; a fully disabled job errors; **`--allocations`** on a disabled IP errors (`kive build` sets `allocations.disabled`). Every target verifies each worker’s `worker.json` matches the database — run **`kive deploy`** first if you see sync errors.

```bash
kive job restart api
kive job run api --target reload
kive job stop api --allocations 10.0.0.2
kive job start api --health_check
kive job run api --target migrate
kive job status api
```

Use **`kive job run --target reload`** after a deploy with **`restart_policy: never`** when you pushed config to disk but want the process to pick it up yourself.

| vs deploy | `kive deploy` | `kive job` |
|-----------|----------------|-------------|
| When | Catalog or job files changed | Ops / one-off lifecycle |
| Sync check | No | Yes (`generation`) |
| Hash skip | Yes | No |

See [job.md](/reference/cli/job).

---

## Health checks

Each job may use **manifest probes**, a **custom command**, or **both** (probes run first):

**Option A — manifest probes** (tcp/http/ssh) in `job.conf` — see [health-check.md](/reference/cli/health-check#built-in-manifest-health-recommended).

**Option B — custom command:**

```text
hook hook_health {
  executed_on("readiness");
};
```

Add **`workspace/jobs/api/_hooks/hook_health/hook.wasm`** (see [hook-api.md](/reference/hook-api)).

Run checks:

```bash
kive health_check
kive health_check --jobs api --wait --verbose
```

Redeploy after fixing health:

```bash
kive deploy --jobs api
```

Force a full redeploy without workspace changes:

```bash
kive deploy --force --jobs api
```

Deploy runs health checks automatically after restart when health is configured.

See [health-check.md](/reference/cli/health-check).

---

## Prometheus monitoring

Add **`_prometheus/`** under each job that exposes metrics (see [prometheus.md](/guides/prometheus)):

```text
workspace/jobs/api/_prometheus/
├── scrape.yaml              # optional
├── alerts/                  # optional
├── runbooks/                # optional
└── dashboards/              # optional
```

After adding or changing `_prometheus/` content:

```bash
kive build
kive deploy --jobs api,...      # app jobs first
kive deploy --jobs kive_prometheus   # assemble rules, dashboards, scrape config
```

Dashboards: kive UI **Observe → Dashboards** (job `_prometheus/dashboards/*.md` chart pages and `*.js` tables). Runbooks: **Alerts → Runbooks** — see [prometheus.md](/guides/prometheus).

---

## Ad-hoc commands on workers

**`kive worker facts`** probes host memory, CPU, and attached block disk usage. Default output includes per-disk **size**, **usage**, and **usage_pct** (print-only). Redirect with **`--generate-workers`** to update **`memory`** / **`cpu`** in **`workspace/workers.conf`** (disk data is not included):

```bash
kive worker facts
kive worker facts --generate-workers > workspace/workers.conf
kive build
```

See [worker.md](/reference/cli/worker).

**`kive run_command`** runs shell on workers (not job workspaces):

```bash
kive run_command "uptime"
kive run_command "df -h /opt/kive" --workers 10.0.0.1,10.0.0.2
kive run_command "hostname" --labels worker --concurrency 4
kive run_command "systemctl status myservice" --health_check
```

Host needs `bash` and `ssh`; workers need `bash` and `timeout`.

See [run-command.md](/reference/cli/run-command).

---

## Disable an allocation temporarily

See [disable and drain](/guides/disable-and-drain) for the full guide (per-allocation, per-job, per-worker, re-enable).

Create or edit **`workspace/disabled.conf`**:

```text
disabled {
  job api { allocations("10.0.0.2"); };
};
```

Disable every job on a worker:

```text
disabled {
  workers("10.0.0.3");
};
```

Disable an entire job everywhere:

```text
disabled {
  job api { };
};
```

Then:

```bash
kive build
kive deploy
```

Disabled allocations are skipped for start/restart/reload/rsync; deploy **stops** them if running and **keeps** artifacts and KV. Re-enable: clear **`disabled.conf`**, **`kive build`**, **`kive deploy`**.

---

## Remove a worker or job

1. Remove the host from **`workers.conf`** or delete **`workspace/jobs/<name>/`**
2. **`kive build`** — marks related allocations **`removed = 1`**
3. **`kive deploy`** — stops jobs, removes deployed job files and **`bin/`** (keeps `data/` and `logs/` on workers)
4. **`kive gc`** — deletes worker `data/`/`logs/`, allocation rows, and KV references

```bash
# after editing workspace
kive build
kive deploy
kive gc
kive gc --retain-days 0   # purge eligible KV history immediately (overrides kive.conf)
kive gc --retain-days 14  # keep deleted KV history longer for this run
```

See [gc.md](/reference/cli/gc).

---

## Partial deploy and dry-run

Check whether deploy would change anything:

```bash
kive deploy --dry-run
```

Deploy only specific jobs (still ordered by `deployment_seq`):

```bash
kive deploy --jobs api,worker
```

If deploy fails partway, fix the issue and re-run — hash tracking resumes unchanged allocations.

Force redeploy when content is already promoted:

```bash
kive deploy --force --jobs api
kive deploy --dry-run --force    # preview
```

Push files without lifecycle — set **`restart_policy: never`** in the manifest (rsync + promote on upgrades; new allocations still **start**):

```bash
kive deploy --dry-run --jobs api    # preview sync actions when policy is never
kive deploy --jobs api
```

For ongoing config-only rollouts with soft apply, prefer **`restart_policy: reload`** — see [Applying changes on workers](/reference/cli/deploy#applying-changes-on-workers).

See [deploy.md](/reference/cli/deploy).

---

## Per-job config overrides

Optional **`workspace/bucket.jobs.conf`**:

```text
job api {
  memory("512 mb");
};
```

If **`workspace/bucket.conf`** sets `jobs_profile("prod")`, use **`bucket.jobs.prod.conf`** instead.

After editing:

```bash
kive build
kive deploy
```

---

## Upgrade kive schema

When a newer kive binary bumps the catalog schema version, **`kive init`** (and server start reinit) applies **additive in-place migrations** and keeps catalog rows. Restart the server or run init; then rebuild only if job content changed:

```bash
kive init    # migrates data/kive.db in place when possible
kive build   # refresh catalog content after manifest changes
```

On a server-managed bucket, update the binary and start the server (or run **Init / upgrade** in Settings). Wipe `data/kive.db` only when a stamp is older than this binary can migrate, or newer than the binary supports.

---

## Rolling upgrades

See [rolling-deploy](/guides/rolling-deploy) for **`max_concurrent_restarts`** and version-only deploys.

---

## Troubleshooting checklist

See [debugging-deploy.md](/guides/debugging-deploy) for a full deploy troubleshooting guide.

| Symptom | Likely fix |
|---------|------------|
| `worker.json` / `generation` mismatch | `kive deploy` |
| Host prerequisite error | Install `ssh`/`rsync`/`python3`/`bun`/`ruby` on CLI host |
| Worker prerequisite error | Deploy runs worker setup before the generation bump; failures include missing packages, host-profile apply errors, and per-job host checks. Retry **`kive worker setup`** or install tools manually. Other causes: setup sudo needs a password, the OS is unsupported, or a RHEL host is not on cgroup v2 |
| No allocations for job | Check selectors vs worker labels; run `kive build` |
| Build resource error | Add `memory`/`cpu` to workers or lower job limits |
| Port collision | Remove duplicate port names; kive assigns unique numbers from the pool |
| `ErrPortRangeExhausted` | Widen `port_range` in `kive.conf` or remove unused jobs/ports |
| `ErrInvalidJobVersion` | Add or fix `version` on jobs in the dependency graph |
| `ErrHookDemandVersionMismatch` | Bump upstream job version or relax `min_version`/`max_version` |
| Upgrade script needs old/new release | Read `CURRENT_VERSION` / `NEW_VERSION` in Makefile or hook env — [deploy.md](/reference/cli/deploy#allocation-version-tracking) |

Concept reference: [concepts.md](/start/concepts)
