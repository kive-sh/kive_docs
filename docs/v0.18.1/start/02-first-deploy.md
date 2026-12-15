---
title: 2. First deploy
---
<!--
Copyright 2025 Kiruba Sankar Swaminathan. All rights reserved.
This documentation is not open source. It is published at https://kive.sh.
Documentation source is not covered by the public-domain dedication.
-->


**Goal:** Create a bucket, register one worker, deploy a `hello` job, and verify it on the worker.

**Prerequisites:** [Chapter 1 — Introduction](/start/01-introduction).

You need:

- **CLI host:** `kive` binary, `bash`, `ssh`, `rsync`, `python3`
- **One worker:** Linux with SSH, `python3`, `make`, `rsync`, `bash`, `timeout` on `PATH`
- **SSH key:** private key authorized for your worker user

For a fuller host checklist (packages, sudo, trust), see [Prepare a worker](/guides/prepare-worker).

---

## Step 1 — Create the bucket

```bash
mkdir my-cluster && cd my-cluster
kive init
```

You should see `kive bucket initialized`. Layout:

```text
kive.conf  data/  workspace/  secrets/  logs/
```

---

## Step 2 — Add your SSH key

```bash
cp ~/.ssh/id_ed25519 secrets/worker.key
chmod 600 secrets/worker.key
```

Edit **`kive.conf`** if your worker user is not `agent`:

```text
ssh {
  user("agent");
  key("worker.key");
};
ssh {
  use_sudo(false);
};
```

The matching public key must be in `~/.ssh/authorized_keys` on the worker.

---

## Step 3 — Register one worker

Edit **`workspace/workers.conf`**:

```text
worker {
  host("10.0.0.1");
  labels("worker");
  memory("4096 mb");
  cpu("2000 mhz");
};
```

Replace `10.0.0.1` with your worker address.

Test SSH:

```bash
ssh -i secrets/worker.key agent@10.0.0.1 echo ok
```

Optionally pin host keys from a trusted network before deploy:

```bash
kive worker trust
```

`kive deploy` and `kive worker setup` pin any worker that is not yet in **`known_hosts`**, then install tools and apply the host profile. You can pre-warm with **`kive worker setup`** or rely on deploy for the first rollout.

---

## Step 4 — Create the hello job

```bash
kive job create hello --selectors worker
```

This creates `workspace/jobs/hello/` with a starter `job.conf` and Makefile.

Replace the Makefile with something minimal:

```bash
cat > workspace/jobs/hello/Makefile <<'EOF'
.PHONY: start stop restart status

start:
	mkdir -p data logs
	echo running > data/status
	date >> logs/start.log

stop:
	echo stopped > data/status

restart: stop start

status:
	@cat data/status 2>/dev/null || echo not running
EOF
```

Ensure **`job.conf`** has at least:

```text
version("1.0.0")
selectors("worker")
resources {
  memory {
    min("64 mb")
    max("256 mb")
  }
  cpu {
    min("100 mhz")
    max("500 mhz")
  }
}
```

Do not put `data/`, `logs/`, or `bin/` in the workspace job folder — those live on the worker at runtime.

---

## Step 5 — Build the catalog

```bash
kive build
```

Build reads workspace and updates `data/kive.db`. It does **not** SSH to the worker.

Inspect:

```bash
kive cat workers
kive cat jobs
kive cat allocations
```

You should see one allocation: `hello` on `10.0.0.1`.

---

## Step 6 — Deploy to the worker

```bash
kive deploy
```

Deploy rsyncs files to `/opt/kive/<bucket_id>/` on the worker and runs **`make start`**. Deploy always runs **`kive build` first**.

---

## Step 7 — Verify on the worker

```bash
kive run_command "cat /opt/kive/*/jobs/hello/data/status"
```

Expected output includes `running`.

Or SSH directly:

```bash
ssh -i secrets/worker.key agent@10.0.0.1 "cat /opt/kive/*/jobs/hello/data/status"
```

---

## Step 8 — Inspect from the CLI host

```bash
kive info
kive cat deployments --jobs hello
```

You now have a bucket, one worker, one job, and one running allocation.

---

## What you learned

- **`kive init`** creates a bucket; **`workers.conf`** lists SSH targets
- A **job** lives under `workspace/jobs/<name>/` with `job.conf` and a **Makefile**
- **`kive build`** updates the local catalog; **`kive deploy`** pushes to workers
- Deploy calls **`make start`** on first deploy to a worker

---

## Next

[Chapter 3 — The model](/start/03-the-model): name bucket, worker, job, and allocation.
