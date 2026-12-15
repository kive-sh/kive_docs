---
title: 3. The model
---
<!--
Copyright 2025 Kiruba Sankar Swaminathan. All rights reserved.
This documentation is not open source. It is published at https://kive.sh.
Documentation source is not covered by the public-domain dedication.
-->


**Goal:** Name the four core ideas from your first deploy and map each to a file or command.

**Prerequisites:** [Chapter 2 — First deploy](/start/02-first-deploy).

---

## Four terms

| Term | One line | Your `hello` example |
|------|----------|----------------------|
| **Bucket** | One kive project directory | `my-cluster/` where you ran `kive init` |
| **Worker** | A cluster node — SSH target | `10.0.0.1` in `workspace/workers.conf` |
| **Job** | A deployable unit | `hello` under `workspace/jobs/hello/` |
| **Allocation** | One job on one worker | `hello` @ `10.0.0.1` (created at build) |

```mermaid
flowchart LR
  workersJson[workers.conf] --> match{labels match selectors?}
  manifest[hello/job.conf] --> match
  match -->|yes| alloc["allocation: hello @ 10.0.0.1"]
  match -->|no| skip[no allocation]
```

Kive creates **allocations** automatically during **`kive build`** when a job's **selectors** match a worker's **labels**. Your `hello` job used `selectors("worker")`; every worker gets the `worker` label automatically.

---

## Bucket vs worker

| | Bucket (CLI host) | Worker |
|---|-------------------|--------|
| **You edit** | `workspace/`, `kive.conf` | Nothing in git — files arrive via deploy |
| **Kive writes** | `data/kive.db`, `tmp/` (scratch, removed after each command) | `/opt/kive/<bucket_id>/jobs/hello/` |
| **Commands** | `kive build`, `kive deploy` | `make start` (called by deploy over SSH) |

The bucket is the **source of truth** for what *should* run. Workers hold **runtime** copies and `data/` that persists across deploys.

---

## Job lifecycle (simple view)

| Event | What kive does on the worker |
|-------|------------------------------|
| First deploy to allocation | rsync files → **`make start`** |
| You change files and deploy again | rsync → **`make restart`** (default) |
| You remove job from workspace + build + deploy | stop + remove deployed files |

Your Makefile defines what `start`, `stop`, and `restart` mean.

---

## Inspect allocations

```bash
kive cat allocations
kive cat allocations --jobs hello --workers 10.0.0.1
```

Columns **`disabled`** and **`removed`** matter later for drain and cleanup. Both `0` means **active**.

---

## What you learned

- **Bucket**, **worker**, **job**, and **allocation** are the core model
- Build creates allocations by matching job selectors to worker labels
- Deploy rsyncs a job tree and runs Makefile targets on each allocation

Glossary: [concepts](/start/concepts). Deep detail: [Reference: resources and placement](/reference/resources-and-placement).

---

## Next

[Chapter 4 — Project files](/start/04-project-files): which paths you edit in git.
