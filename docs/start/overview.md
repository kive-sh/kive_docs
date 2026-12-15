---
title: Overview (checklist)
---
<!--
Copyright 2025 Kiruba Sankar Swaminathan. All rights reserved.
This documentation is not open source. It is published at https://kive.sh.
Documentation source is not covered by the public-domain dedication.
-->


> **Learning kive?** Read the [tutorial](/start/) chapters 1–8 first. Use this page as a **feature checklist** afterward.

Kive **deploys database kits on a fixed Linux SSH fleet**, with no agent on the workers.

**For** teams that manage jobs on a fixed Linux SSH fleet — declare workers and jobs in a bucket, build a catalog, and deploy over SSH/rsync. One project / one bucket. **Not for** baseline OS/package config; systemd-only single-host supervision; or Kubernetes-native workloads.

A **CLI host** holds a local **bucket**: SQLite catalog, encrypted KV, secrets, and staged files. **Workers** are reached over **SSH** and **rsync**. Nothing kive-specific is installed on workers except what you deploy.

Related: [tutorial](/start/) · [concepts](/start/concepts) · [commands](/reference/cli/commands) · [configuration](/reference/configuration) · [reference stacks](/guides/reference-stacks)

---

## Core capabilities

| Area | What kive can do |
|------|-------------------|
| **Catalog & placement** | Workers in `workers.conf`; jobs with **selectors**; auto **allocations** — [resources-and-placement](/reference/resources-and-placement) |
| **Build** | Reconcile workspace → `kive.db`; validate resources; TLS generation — [build](/reference/cli/build) |
| **Deploy** | Rsync; Makefile **`start` / `restart` / `reload`**; hash skip; `--dry-run` — [deploy](/reference/cli/deploy) |
| **Rolling upgrades** | `max_concurrent_restarts`, health gates, `rollout_order` — [rolling-deploy](/guides/rolling-deploy) |
| **Dependencies** | Job **demands** → `deployment_seq` waves — [deployment-sequence](/reference/deployment-sequence) |
| **Hooks** | Python/Bun on CLI host — [hooks-tutorial](/guides/hooks-tutorial), [hook-api](/reference/hook-api) |
| **Health** | Manifest probes and/or **`health_check`** commands — [health-check](/reference/cli/health-check) |
| **Maintenance** | **`disabled.conf`** drain — [disable-and-drain](/guides/disable-and-drain) |
| **Day-2 ops** | `kive job`, `run_command`, `gc` — [day-2-ops](/guides/day-2-ops) |
| **State & secrets** | Layered KV; encrypted secrets — [kv/namespaces](/reference/kv/namespaces) |
| **TLS** | Bucket CA; per-job certs — [certs](/reference/certs) |
| **Templates** | Go `.tpl` at deploy — [templates-tutorial](/guides/templates-tutorial), [templates](/reference/templates) |
| **Prometheus** | `_prometheus/` scrape, alerts, runbooks, dashboards — [prometheus](/guides/prometheus) |
| **Server** | Multi-bucket HTTP API + ops UI — [server](/reference/cli/server) |
| **Push** | Replace server bucket source — [workflows](/guides/cli-and-server-workflows), [push](/reference/cli/push) |
| **Bucket promotion** | Server-only env layers (soak, schedule, force) — [bucket-promotion](/guides/bucket-promotion), [server](/reference/cli/server/#bucket-layer-promotion) |
| **Failure webhooks** | Server-only run-failure notify — [failure-webhooks](/guides/failure-webhooks), [server](/reference/cli/server/) |
| **Deploy order** | `deployment_priority` / `deployment_order` / demands → `deployment_seq` — [deployment-sequence](/reference/deployment-sequence) |

Default flow (tutorial path):

```text
hand-edit workspace → kive build → kive deploy → health_check / job ops → gc
```

Optional server path (see [CLI and server workflows](/guides/cli-and-server-workflows/)):

```text
hand-edit workspace → kive build → kive push [--server-deploy] → …
```
---

## Where kive is strong

1. **No agents** — workers need SSH, `make`, `python3`, `rsync`, `bash`
2. **Declarative + incremental deploy** — content hashes; dry-run; `kive cat deployments`
3. **Multi-job orchestration** — dependency waves; rolling restarts with health gates
4. **Hooks and KV** — migrations, secrets, custom lifecycle on the CLI host
5. **Operational tooling** — disable/drain, GC, cert renewal, structured logs

---

## Reference stacks

Minimal job trees you can copy from the public repo (`examples/`). Full walkthrough: [Reference stacks](/guides/reference-stacks).

| Stack | Example path | What it shows |
|-------|--------------|---------------|
| **Compose API** | `examples/compose-api/` | Docker Compose HTTP service, ports, health |
| **systemd service** | `examples/systemd-service/` | Unit install via Makefile, small `bin/` process |
| **Prometheus** | `examples/prometheus/` | Prometheus + node_exporter + `_prometheus/` |

Scaffolds without copying trees: `kive job create … --runtime=compose|systemd|quadlet` — [job CLI](/reference/cli/job).

---

## Intentional limits

| Limit | Detail |
|-------|--------|
| **Bucket shape** | One local Git bucket per project. `kive server` manages many buckets under `--root` |
| **SSH-centric** | No native service mesh or container runtime — use Compose, systemd, or Quadlet from your Makefile |
| **Label-based placement** | Not dynamic bin-packing |
| **Makefile lifecycle** | You bring process supervision via Makefile |
| **Not a substitute for** | Baseline OS/package config, systemd-only single-host ops, or Kubernetes-native scheduling |

---

## Further reading

- [Tutorial](/start/) · [concepts](/start/concepts)
- [Reference stacks](/guides/reference-stacks) · [Guides](/guides/) · [Reference](/reference/)
