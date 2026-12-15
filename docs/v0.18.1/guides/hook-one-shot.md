---
title: One-shot hooks
---
<!--
Copyright 2025 Kiruba Sankar Swaminathan. All rights reserved.
This documentation is not open source. It is published at https://kive.sh.
Documentation source is not covered by the public-domain dedication.
-->


Hooks always run in **batches**. Each script process sees batch env vars:

| Variable | Single-batch run |
|----------|------------------|
| `BATCH_INDEX` | `0` |
| `BATCH_COUNT` | `1` |
| `BATCH_ALLOCATIONS` | Comma-separated IPs in that sole batch (one or many workers) |

A **one-shot** run means the hook completes in **one batch** — no second wave with `BATCH_INDEX=1`. Use this for operator maintenance, global migrations, or scripts that must see every allocation at once.

See also: [hooks.md](/reference/cli/hooks) · [hook-api.md](/reference/hook-api#batching)

---

## One worker

When the job has **one active allocation**, every `cli` / deploy event naturally produces `BATCH_COUNT=1` and `BATCH_INDEX=0`.

```bash
kive hooks hook_status api --verbose
```

To target **one worker** while others stay active, register the hook for **`job_control`** (not only **`cli`**) and pass **`--allocations`**:

```bash
kive job run api --target migrate --allocations 10.0.0.2
```

Kive runs the **`job_control`** script on that worker only. Env includes `TARGET=migrate`, `BATCH_COUNT=1`, and `BATCH_ALLOCATIONS=10.0.0.2`.

**`kive hooks`** has no worker filter — it always includes **all active** allocations for the job.

---

## All workers in one batch

Set **`max_concurrent_restarts`** in `job.conf` to at least the number of active allocations, then rebuild:

```text
  selectors("worker");
  max_concurrent_restarts(8);
  hook hook_cluster_status {
    executed_on("cli");
  };

```

```bash
kive build
kive hooks hook_cluster_status api --verbose
```

Every active worker runs in parallel inside batch `0`. Scripts see `BATCH_COUNT=1` and `BATCH_ALLOCATIONS` listing all IPs (order follows **`rollout_order`**).

Tune **`max_concurrent_restarts`** back down before production deploys if you normally roll in smaller bursts — see [rolling-deploy.md](/guides/rolling-deploy).

---

## Guard in the script

Kive starts **one hook process per allocation** in each batch. Every process in the same batch wave sees the same `BATCH_*` env, but each has its own `ALLOCATION_INDEX`. A check like `BATCH_COUNT == 1` alone still runs on **every** allocation — not once per `kive` invocation.

For logic that must run **exactly once** (leader election, global setup, one-time debug logging), guard with **`kivewasm.IsOneShot()`**. It is true on the first allocation of batch 0 (`BATCH_INDEX == "0"` and `ALLOCATION_IP` equals the first entry in `BATCH_ALLOCATIONS`), falling back to `ALLOCATION_INDEX == "0"` when `BATCH_ALLOCATIONS` is unset:

```go
if kivewasm.IsOneShot() {
    fmt.Println("BATCH_ALLOCATIONS=" + os.Getenv("BATCH_ALLOCATIONS"))
    fmt.Println("BATCH_COUNT=" + os.Getenv("BATCH_COUNT"))
    fmt.Println("BATCH_INDEX=" + os.Getenv("BATCH_INDEX"))
}
```

Env vars are always strings — compare to `"0"`, not `0`, when checking raw env.

Other helpers for per-allocation or per-wave logic:

```go
func isSingleBatch() bool {
	v := os.Getenv("BATCH_COUNT")
	return v == "" || v == "1"
}

func isFirstBatch() bool {
	v := os.Getenv("BATCH_INDEX")
	return v == "" || v == "0"
}

// Per-allocation work on every worker when the invocation is one batch wave
if isSingleBatch() {
	updateLocalState()
}

// Per-allocation work only in the first batch wave of a rolling deploy
if isFirstBatch() {
	prepareCanary()
}
```

| Check | Use when |
|-------|----------|
| `BATCH_COUNT == "1"` | Entire invocation is a single batch wave (all workers parallel) |
| `BATCH_INDEX == "0"` | Logic should run only in the first batch wave of a rolling deploy |
| `kivewasm.IsOneShot()` | Logic must run **exactly once** (leader / debug print / global setup) |
| `ALLOCATION_IP` in `BATCH_ALLOCATIONS` | Logic scoped to workers in the current batch |

---

## Events compared

| How you invoke | Event | Worker scope | One batch (`INDEX=0`, `COUNT=1`) |
|----------------|-------|--------------|----------------------------------|
| `kive hooks …` | `cli` | All active | One worker, or `max_concurrent_restarts` ≥ active count |
| `kive job run … --allocations ip` | `job_control` | Filtered actives | One IP in `--allocations`, or batch size ≥ filtered count |
| `kive deploy` | deploy hooks | Varies by event | Same rules; batch width from manifest |

Deploy **`pre_deploy`** / **`post_deploy`** / **`post_build`** follow the same batch rules as **`cli`**. Override order for the run with **`PutRolloutOrder`** in **`pre_deploy`** if needed — [hook-api.md](/reference/hook-api).

---

## Checklist

1. Add **`executed_on`** (`cli` for ad-hoc, or `job_control` for per-worker **`kive job run`**).
2. Set **`max_concurrent_restarts`** (and rebuild) when all workers must share `BATCH_COUNT=1`.
3. Test: `kive hooks hook_<name> <job> --verbose` and confirm env in logs or script output.
4. Restore manifest batch size before rolling production deploys.
