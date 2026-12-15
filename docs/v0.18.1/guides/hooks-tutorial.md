---
title: "Tutorial: Hooks"
---
<!--
Copyright 2025 Kiruba Sankar Swaminathan. All rights reserved.
This documentation is not open source. It is published at https://kive.sh.
Documentation source is not covered by the public-domain dedication.
-->


**Hooks** are wasip1 modules at `workspace/jobs/<job>/_hooks/<name>/hook.wasm`, or one shared `workspace/jobs/<job>/_hooks/hook.wasm` that dispatches on `HOOK`. Source for the hook lives in that directory. They run on the **kive CLI host** (not on workers) once per **non-removed allocation** (includes disabled), with access to kive’s **runtime HTTP API** and **KV store**. A flat `_hooks/<name>.wasm` file is not a hook.

Use them for migrations, secret handling, config generation, and deploy hooks — not for long-running services (those use the job **Makefile** on workers).

Prerequisites: [First deploy](/start/02-first-deploy) · Deep dive: [hook-api](/reference/hook-api)

---

## Step 1 — Declare a command

Edit **`workspace/jobs/api/job.conf`**:

```text
  version("1.0.0");
  selectors("worker");
  hook hook_migrate {
    executed_on("cli", "pre_deploy");
  };
  hook hook_health {
    executed_on("readiness");
  };

```

Rules enforced at build:

- Command names must start with **`hook_`**
- **`executed_on`** must use allowed events: `post_build`, `pre_deploy`, `post_deploy`, `job_control`, `liveness`, `readiness`, `cli`, `after_allocation_started`, `after_allocation_stopped`, `after_allocation_restarted`
- Manifest **`health_check`** probes and **`liveness`** / **`readiness`** hooks may be used together (probes run first)
- Matching module must exist: `_hooks/<name>/hook.wasm` or the shared `_hooks/hook.wasm` (a flat `_hooks/<name>.wasm` is not accepted)

---

## Step 2 — Add the module

**`workspace/jobs/api/_hooks/hook_migrate/main.go`** (compile to `hook.wasm` in that directory):

```go
package main

import (
	"fmt"

	"kivewasm"
)

func main() {
	fmt.Printf("migrate %s on %s alloc=%s\n", kivewasm.JobName(), kivewasm.AllocationIP(), kivewasm.AllocationID())
	jobName, err := kivewasm.NewClient().GetStoreValue("kive/job/api", "job_name", 0)
	if err != nil {
		panic(err)
	}
	fmt.Printf("job name from KV: %s\n", jobName)
}
```

```bash
cd workspace/jobs/api/_hooks/hook_migrate
GOOS=wasip1 GOARCH=wasm go build -o hook.wasm .
```

Kive runs the module in-process. WASI preview 1 has no sockets, so the guest reaches the hook runtime through the host import `kive.call`, which dispatches to the in-process handler. The [`kivewasm`](https://github.com/kive-sh/kive/tree/main/hooks/sdk/go/kivewasm) package wraps that import. `kive build` checks that `_hooks/<name>/hook.wasm` or `_hooks/hook.wasm` exists; it does not compile the module.

---

## Step 3 — Build and run from CLI

```bash
kive build
kive hooks hook_migrate api --verbose
```

Batch width comes from **`max_concurrent_restarts`** in the job manifest (same as deploy). Override worker order with **`PutRolloutOrder`** in the module if needed.

The module needs no interpreter on PATH. Deploy still requires **`python3`** and **`bash`** on the CLI host for `runner.py` and worker scripts.

---

## Step 4 — Wire into deploy

With **`pre_deploy`** in `executed_on`, **`kive deploy`** runs the command automatically before staging that job’s wave:

```bash
kive deploy --jobs api
```

Other useful events:

| Event | When it runs |
|-------|----------------|
| `post_build` | End of `kive build` (build fails if hook fails) |
| `pre_deploy` | Before rsync for that job |
| `post_deploy` | After successful rollout |
| `job_control` | Instead of default `make start/stop/restart` |
| `liveness` / `readiness` | `kive health_check` and after deploy restart |
| `cli` | `kive hooks` only |
| `after_allocation_started` | After each Makefile **start** batch |
| `after_allocation_restarted` | After each Makefile **restart/reload** batch |
| `after_allocation_stopped` | When an allocation is stopped (including disable/reconcile) |

---

## Step 5 — Dependencies and version

If **`api`** must deploy after **`database`**, both jobs need explicit **`version`** fields. Declare a **job-only** demand on a hook in **`api`** — the upstream job does not need its own hook or `_hooks/` script:

```text
version("2.0.0")
selectors("worker")
hook hook_migrate {
  executed_on("pre_deploy");
  demands {
    job("database");
    config {
      min_version("1.0.0");
    }
  }
}
```

**`database/job.conf`** needs at least:

```text
version("1.0.0")
selectors("worker")
```

**`kive build`** verifies the upstream job exists, both sides declare **`version`**, and upstream version satisfies **`min_version`** / **`max_version`**. Build sets **`deployment_seq`** so **`database`** deploys before **`api`**.

### Optional: hook-specific demand

Add **`demands.hook`** only when an upstream hook must answer **`GET /demands`** (reverse dependency lookup). Example:

```text
hook hook_migrate {
  executed_on("pre_deploy");
  demands {
    job("database");
    hook("hook_schema");
    config {
      min_version("1.0.0");
    }
  }
}
```

Full reference: [manifest.md](/reference/manifest#version) · [deployment-sequence.md](/reference/deployment-sequence) · deploy upgrade env: [deploy.md](/reference/cli/deploy#allocation-version-tracking)

---

## Step 6 — Health check command

```bash
kive health_check --jobs api --wait --verbose
```

Or trigger after manual restart:

```bash
kive job restart api --health_check
```

---

## KV and secrets from commands

Commands read/write KV via the runtime API (`GetStoreValue(namespace, key, version)`, `PutJobVariable`, `PutJobSecret`, …). Version `0` is the current value and `-1` is the prior one. Build populates namespaces such as:

- `kive/worker/<ip>` — worker metadata
- `kive/job/<job>` — job metadata
- `kive/job/<job>/worker/<ip>` — per-allocation certs and vars

Template files (`.tpl`) rendered at deploy use the same data. See [hook-api.md](/reference/hook-api) (runtime API) and [KV persistence](/reference/kv/persistence) / [templates.md](/reference/templates).

---

## Quick reference

```bash
kive build                                    # validates commands + scripts
kive hooks <hook> [job] [--verbose]  # event: cli; omit job to run on all matching jobs
kive deploy                                   # pre/post_deploy, job_control
kive health_check --jobs <job>
kive cat hooks                         # list registered commands
```

Next: [day-2-ops.md](/guides/day-2-ops) · [concepts.md](/start/concepts)
