---
title: Reference stacks
---
<!--
Copyright 2025 Kiruba Sankar Swaminathan. All rights reserved.
This documentation is not open source. It is published at https://kive.sh.
Documentation source is not covered by the public-domain dedication.
-->


**Goal:** Deploy one of three copyable stacks — Compose API, systemd service, or Prometheus — from the public `examples/` tree.

**Prerequisites:** [First deploy](/start/02-first-deploy) (bucket, SSH worker labeled `worker`, successful `hello` deploy).

**For / not for:** teams that manage jobs on a fixed Linux SSH fleet — declare workers and jobs in a bucket, build a catalog, and deploy over SSH/rsync. One project / one bucket. Not for baseline OS/package config; systemd-only single-host supervision; or Kubernetes-native workloads. See [Overview](/start/overview).

Source trees live in the public repo under [`examples/`](https://github.com/kive-sh/kive/tree/main/examples). Clone or copy from a release checkout; paths below assume the repo root is on disk next to your bucket (adjust as needed).

---

## Choose a stack

| Stack | Copy from | Job name(s) | Worker needs |
|-------|-----------|-------------|--------------|
| [Compose API](#compose-api) | `examples/compose-api/compose_api/` | `compose_api` | Docker + Compose plugin |
| [systemd service](#systemd-service) | `examples/systemd-service/systemd_service/` | `systemd_service` | systemd + passwordless sudo for unit install |
| [Prometheus](#prometheus) | `examples/prometheus/{node_exporter,kive_prometheus}/` | `node_exporter`, `kive_prometheus` | Docker + Compose plugin |

Scaffolds without full trees: `kive job create <name> --runtime=compose|systemd|quadlet` — [job CLI](/reference/cli/job).

---

## Compose API

HTTP service via Docker Compose, port reservation, and HTTP readiness.

### Steps

1. Copy the job into the bucket:

   ```bash
   cp -R examples/compose-api/compose_api workspace/jobs/compose_api
   ```

2. Build and deploy:

   ```bash
   kive build
   kive deploy --jobs compose_api
   ```

3. Verify:

   ```bash
   kive health_check --jobs compose_api --wait --verbose
   kive job status compose_api
   ```

### What you get

- `hashicorp/http-echo` listening on the reserved `compose_api_http_port`
- Makefile targets matching the Compose scaffold (`start` / `stop` / `status` / `logs`)
- Manifest `health_check` HTTP probe on `/`

Details in [`examples/compose-api/README.md`](https://github.com/kive-sh/kive/tree/main/examples/compose-api).

---

## systemd service

Makefile installs editable `job.service` and a separate harden drop-in under `/etc/systemd/system`, enables it, and runs `bin/systemd_service`.

### Steps

1. Copy and ensure the binary is executable:

   ```bash
   cp -R examples/systemd-service/systemd_service workspace/jobs/systemd_service
   chmod +x workspace/jobs/systemd_service/bin/systemd_service
   ```

2. Build and deploy:

   ```bash
   kive build
   kive deploy --jobs systemd_service
   ```

3. Verify:

   ```bash
   kive health_check --jobs systemd_service --wait --verbose
   kive job status systemd_service
   ```

### What you get

- Unit `kive-systemd_service.service` (name from Makefile `JOB_NAME`)
- SSH liveness probe: `systemctl is-active …`
- Override `SYSTEMCTL` / `INSTALL` / `REMOVE` if sudo is unavailable

Details in [`examples/systemd-service/README.md`](https://github.com/kive-sh/kive/tree/main/examples/systemd-service).

---

## Prometheus

`node_exporter` publishes metrics and a `_prometheus/` scrape/alert pack; the `kive_prometheus` job assembles scrape configs and rules at deploy.

### Steps

1. Copy both jobs:

   ```bash
   cp -R examples/prometheus/node_exporter workspace/jobs/node_exporter
   cp -R examples/prometheus/kive_prometheus workspace/jobs/kive_prometheus
   ```

2. Build and deploy together (so scrape targets expand with live allocations):

   ```bash
   kive build
   kive deploy --jobs node_exporter,kive_prometheus
   ```

3. Verify:

   ```bash
   kive health_check --jobs node_exporter,kive_prometheus --wait --verbose
   kive cat prometheus
   kive job run node_exporter --target test
   kive job run kive_prometheus --target test
   ```

### What you get

- Compose-based Prometheus with `{{ scrapeConfigs }}` / `{{ ruleFiles }}`
- `node_exporter` `_prometheus/scrape.yaml` using `kive:port/node_exporter_metrics_port`
- A sample alert when the scrape target is down

Full `_prometheus/` semantics: [Prometheus guide](/guides/prometheus). Example README: [`examples/prometheus/`](https://github.com/kive-sh/kive/tree/main/examples/prometheus).

---

## Related

- [Prepare a worker](/guides/prepare-worker) — Docker, sudo, packages
- [Templates tutorial](/guides/templates-tutorial) — `.tpl` / Compose ports
- [Overview](/start/overview) — capability checklist and intentional limits
- [Job create](/reference/cli/job) — scaffold a job from a runtime template
