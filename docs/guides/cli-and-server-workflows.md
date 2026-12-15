---
title: "CLI and server workflows"
description: Two ways to build and deploy — from a local CLI host, or push to kive server for build and optional deploy.
---
<!--
Copyright 2025 Kiruba Sankar Swaminathan. All rights reserved.
This documentation is not open source. It is published at https://kive.sh.
Documentation source is not covered by the public-domain dedication.
-->


The default product is the **CLI host** path (tutorial: hand-edit → `kive build` → `kive deploy`). The server path uses `kive server`, `kive push`, and `kive edit` from `make build`.

Kive supports **two operating models**. Same workspace and manifests; different where the catalog lives and who SSHs to workers.

| Model | Catalog / secrets | Who runs build | Who SSHs to workers |
|-------|-------------------|----------------|---------------------|
| **CLI host** | Local project bucket | Your machine | Your machine |
| **Server** | Bucket under `kive server --root` (dir named by 6-char `bucket_id`) | Server process | Server process |

**When to use**

- **CLI host** — laptop, bastion, or CI that can reach workers; one checkout = one live bucket (tutorial path).
- **Server** — shared ops UI / API, multi-environment buckets, or workers only reachable from a fixed control host. You edit in Git locally, then **`kive push`**.

**Prerequisites:** [Tutorial](/start/) chapters 1–6 (build vs deploy). For the server path: a running [kive server](/reference/cli/server/) and a target bucket id.

---

## Model A — CLI host (build + deploy)

```mermaid
flowchart LR
  edit[Edit workspace] --> build["kive build"]
  build --> db[(Local kive.db)]
  db --> deploy["kive deploy"]
  deploy --> workers[Workers via SSH/rsync]
```

### Steps

1. Work in a local bucket (`kive init` or an existing Git project).
2. Put the SSH private key in `secrets/` and run `kive worker trust` as needed.
3. Edit `workspace/` / `kive.conf` / templates.
4. **`kive build`** — updates the local catalog only (no deploy).
5. **`kive deploy`** — this host rsyncs and runs lifecycle on workers.
6. Day-2 from the same directory: `health_check`, `job`, `gc`, …

```bash
kive build
kive deploy
kive health_check
```

### Verify

```bash
kive cat allocations
kive cat deployments
kive logs show --job <job> --format human
```

Workers must accept SSH from **this** host. Details: [build](/reference/cli/build/), [deploy](/reference/cli/deploy/).

---

## Model B — Server (push → build → optional deploy)

Local Git stays the **source of truth for files you edit**. The server bucket holds the **live catalog**, KV, secrets, known_hosts, and deploy history. The UI does not edit `workspace/`; only **push** (and source rollback) replace user source.

```mermaid
flowchart LR
  edit[Edit local workspace] --> push["kive push"]
  push --> lbuild["Local catalog build"]
  lbuild --> bundle[Source tar with bundle.json]
  bundle --> sbuild[Server build]
  sbuild --> sdeploy["Optional server deploy"]
  sdeploy --> workers[Workers via server SSH]
```

### What push does

1. Always runs a local **`kive build`** first (bundle version + producer Git hash).
2. Uploads a tar (`bundle.json` plus `kive.conf`, workspace root confs, optional promotion/webhook/observe confs, and source trees) — local KV, CA keys, allocations, and runtime rows are **not** transferred. Those source files are tar members, not a SQLite snapshot.
3. On the server: replace `kive.conf`, `workspace/`, `templates/` (and optional block-conf `promotion.conf` / `webhook.conf`); **preserve** `data/` (including `data/.ssh/`), `logs/`, `secrets/`, revisions. Examples: [configuration — promotion.conf / webhook.conf](/reference/configuration/#promotionconf-and-webhookconf-bucket-root-server-only).
4. The **`kive push` CLI always requests a server-side build** and streams Activity until the run ends.
5. Add **`--server-deploy`** to run **build then deploy** in the same push run (SSH from the **server**).

Bare API `POST …/push` without query params can skip build; the CLI never does that.

### Steps — bootstrap once

1. Run `kive server` with a root that is **not** a bucket directory. Create a bucket in the UI (6-char `bucket_id`).
2. In your local Git bucket, add **`push.conf`** with that `server` and `bucket_id` **before the first `kive init`** when possible. Init records the id in `data/kive.db`; build checks it still matches `push.conf`.
3. Upload the worker SSH key and establish trust for that **server** bucket (UI or API) — not the laptop’s `secrets/` unless you copy them onto the server.
4. Keep editing in your local Git bucket.

**`push.conf` and local `bucket_id`:** When `push.conf` exists, `kive build` requires the catalog id in **`data/`** to equal `push.conf` `bucket_id`. A mismatch fails with both values and how to fix it: update **`push.conf`** to match the catalog, or remove **`data/`** (catalog and SSH host pins — **`secrets/`** and **`logs/`** stay), run **`kive init`**, **`kive worker trust`**, then **`kive build`**. Without `push.conf`, local init still assigns a random id as before.

### Steps — ship source (build on server)

```bash
KIVE_SERVE_TOKEN=... kive push
```

Local catalog build, then upload. Server builds the catalog. Deploy separately from the UI/API, or use the next recipe.

### Steps — ship source + deploy in one push

```bash
KIVE_SERVE_TOKEN=... kive push \
  --server-deploy
```

Same as above, then the server runs deploy using **its** secrets and known_hosts.

### Revisions and rollback

| Pointer | Meaning |
|---------|---------|
| `current` | Live source after the latest push commit |
| `last_successful` | Latest revision whose **server** build succeeded |

```bash
KIVE_SERVE_TOKEN=... kive push revisions

KIVE_SERVE_TOKEN=... kive push rollback
```

Rollback restores a retained revision and **rebuilds**; it **does not** deploy. Flags and failure modes: [push](/reference/cli/push/).

### Verify

- CLI streams the push run to completion (exit status).
- UI **Activity** / server `logs/runs/<run-id>/kive.log`.
- After deploy: allocations and health from the **server** bucket (UI or API), not your disposable local `kive.db`.

---

## Side-by-side

| | CLI host | Server |
|--|----------|--------|
| Live catalog | Local `data/kive.db` | `<root>/<bucket_id>/data/` |
| Local `kive build` | Updates the live catalog (also implicit in `kive deploy`) | Implicit in `kive push` (upload bundle); standalone build still valid |
| Auth for ship | None | `KIVE_SERVE_TOKEN` |
| Multi-environment | One checkout per env, or careful switching | Many server buckets; one Git source can push to each |
| Source edits on kive | Direct files | Push / rollback only |
| Deploy trigger | `kive deploy` | UI/API deploy, `--server-deploy`, or [bucket promotion](/guides/bucket-promotion/) |

Local bucket directory id (if any) is **not** the server target. Set the server URL and bucket id in `push.conf` (`push { server("…"); bucket_id("…"); }`).

---

## Choose a path

| Goal | Use |
|------|-----|
| Learn kive / single operator | Model A — [tutorial](/start/) |
| Shared UI, CI pushes to prod bucket | Model B — push; add `--server-deploy` or deploy in UI |
| Build on server, roll out later | `kive push` without `--server-deploy`, then UI/API deploy |
| Atomic ship + rollout | `kive push --server-deploy` |
| Promote workspace across env buckets | [Bucket promotion](/guides/bucket-promotion/) (server only) |
| Alert on failed server runs | [Failure webhooks](/guides/failure-webhooks/) (server only) |

Day-2 on a server bucket: [day-2 ops — server-managed bucket](/guides/day-2-ops/#operate-a-server-managed-bucket). Server reference: [server](/reference/cli/server/).

---

## Related

- [push](/reference/cli/push/) — flags, revisions, rollback
- [server](/reference/cli/server/) — API, ownership, promotion
- [bucket-promotion](/guides/bucket-promotion/) — soak, schedule, force promote
- [failure-webhooks](/guides/failure-webhooks/) — server / per-bucket failure notify
- [build](/reference/cli/build/) · [deploy](/reference/cli/deploy/)
- [logging](/reference/observability/logging/) — push client vs server run logs
