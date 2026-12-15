---
title: 1. Introduction
---
<!--
Copyright 2025 Kiruba Sankar Swaminathan. All rights reserved.
This documentation is not open source. It is published at https://kive.sh.
Documentation source is not covered by the public-domain dedication.
-->


**Goal:** Understand what kive does and where each piece runs before you type any commands.

**Prerequisites:** Linux basics (SSH, `make`). No prior kive experience.

---

## The idea

You have a fixed set of Linux machines — a small cluster. You want to:

- declare which services run on which machines
- copy files and run `make start` / `make restart` in a controlled order
- see what is deployed and what changed

Kive deploys **database kits** on that fleet, with no agent on the workers. You run one CLI on a **control machine** (laptop, bastion, or CI runner). That machine holds a **bucket** — project files and a local catalog. **Workers** are ordinary hosts you reach with **SSH** and **rsync**. Nothing kive-specific is installed on workers until you **deploy** job files there.

The tutorial builds a hand-written `hello` job so you see the full loop: edit workspace → build catalog → deploy.

If you already use shell scripts, Makefiles, and SSH to manage hosts, kive formalizes that into a catalog, a build step, and rolling deploys.

---

## What runs where

```mermaid
flowchart TB
  subgraph cliHost [CLI host]
    workspace["workspace/ (you edit)"]
    kiveDb["data/kive.db (catalog)"]
    secrets["secrets/ (SSH key)"]
  end
  subgraph workerHost [Worker 10.0.0.1]
    jobDir["/opt/kive/.../jobs/hello/"]
  end
  cliHost -->|"deploy: rsync + ssh"| workerHost
```

| Location | What happens there |
|----------|-------------------|
| **CLI host** | `kive build`, `kive deploy`, hook scripts |
| **Workers** | Your app files, Makefile targets, runtime `data/` on disk |

Kive does **not** replace Docker or systemd. Your job **Makefile** calls them; kive calls the Makefile during deploy.

---

## The usual loop

```text
hand-edit workspace → kive build → kive deploy → operate → kive gc
```

| Step | Touches workers? |
|------|------------------|
| **edit files** | No — files under `workspace/` |
| **build** | No — updates local catalog only |
| **deploy** | Yes — rsync + `make start` / `restart` |
| **gc** | Yes — cleanup after you remove jobs or workers from workspace |

---

## What you learned

- Kive orchestrates a **fixed worker pool** over **SSH**, with no agent on workers
- The **CLI host** holds the bucket; **workers** run what you deploy
- Work flows: **hand-edit workspace → build → deploy**

---

## Next

[Chapter 2 — First deploy](/start/02-first-deploy): deploy a simple `hello` job step by step.
