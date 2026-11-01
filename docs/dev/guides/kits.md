---
title: Kits
---

Kive is the **runtime**. A **kit** is what you deploy — a packaged job tree you import into a bucket, size for your fleet, then build and deploy over SSH.

## When to use

- You have (or will receive) a kit zip or job tree and want it running on a fixed Linux SSH fleet.
- You want placement, rolling deploy, and health checks without writing a custom deploy script per service.
- You have one project / one bucket — not a shared platform for many teams.

**Prerequisites:** [Introduction](/start/01-introduction) and [First deploy](/start/02-first-deploy) (bucket, workers, first deploy).

## When not to use kits this way

- **OS / package / user bootstrap** — prepare the host first: [prepare a worker](/guides/prepare-worker).
- **A shared platform for many teams** — kive is one bucket, a known worker list.

---

## Kits in progress

These kits are in progress and not yet publicly available:

| Kit | What it runs |
|-----|-------------|
| **postgres** | Self-hosted Postgres HA |
| **zookeeper** | ZooKeeper ensemble |
| **observable** | Observability stack |

---

## What a kit is

A kit is a deployable job folder: at minimum `job.conf` (or `job.conf.bt`) and a **Makefile** with lifecycle targets (`start`, `stop`, `restart`, `reload`). Kits may also include templates, hooks, `_prometheus/` scrape and alerts, and docs.

You do **not** need to edit kit internals to run them. You configure **workers** and **sizing** in the bucket.

## What kive does (the runtime)

| Step | Role |
|------|------|
| Import | Land the kit under `workspace/jobs/<name>/` |
| Place | Match job **selectors** to worker **labels** at **`kive build`** |
| Deploy | Rsync + Makefile lifecycle over SSH; rolling batches; optional health gates |
| Day-2 | Job control, disable/drain, logs |

Import by copying a job tree into `workspace/jobs/` by hand, or via the local edit UI when available.

---

## Typical flow

```text
import kit → edit workers.conf + bucket.jobs.conf → kive build → kive deploy
```

1. **Import** the kit (copy into `workspace/jobs/<name>/`).
2. **List workers** in `workspace/workers.conf` with labels that match the kit’s selectors.
3. **Size** the job in `workspace/bucket.jobs.conf` (memory, cpu, and any kit-specific fields).
4. Run **`kive build`**, then **`kive deploy`**.
5. Verify with **`kive health_check`** / **`kive job status`** as needed.

Rolling upgrades: [rolling deploy](/guides/rolling-deploy).

---

## Next

- [First deploy](/start/02-first-deploy) — `hello` on one worker
- [Rolling deploy](/guides/rolling-deploy) — batch upgrades across workers
- [Prepare a worker](/guides/prepare-worker) — host checklist before deploy
