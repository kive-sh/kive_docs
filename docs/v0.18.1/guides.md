---
title: Guides
---
<!--
Copyright 2025 Kiruba Sankar Swaminathan. All rights reserved.
This documentation is not open source. It is published at https://kive.sh.
Documentation source is not covered by the public-domain dedication.
-->


Task-oriented documentation. Pick a guide by what you need to do.

**Format:** when to use → prerequisites → numbered steps → verify → related Reference links.

For schemas and flags, follow links into [Reference](/reference/). Guides do not duplicate Reference tables.

**Prerequisites:** complete the [tutorial](/start/) (at least chapters 1–2) unless noted below.

| Guide | When to read | Prerequisites |
|-------|--------------|---------------|
| [prepare-worker](/guides/prepare-worker) | Packages, SSH user, trust, and verify a new worker host | Tutorial ch. 2 |
| [reference-stacks](/guides/reference-stacks) | Copy Compose API, systemd, or Prometheus from `examples/` | Tutorial ch. 2 |
| [rolling-deploy](/guides/rolling-deploy) | Batch sizes, `rollout_order`, rolling upgrades | Tutorial ch. 6 |
| [debugging-deploy](/guides/debugging-deploy) | Skipped deploys, dry-run, partial rollouts, logs | Tutorial ch. 6 |
| [disable-and-drain](/guides/disable-and-drain) | Pause workers, jobs, or single allocations | Tutorial ch. 7 |
| [day-2-ops](/guides/day-2-ops) | Job control, health, GC, upgrades | Tutorial ch. 8 |
| [hooks-tutorial](/guides/hooks-tutorial) | Python/Bun hooks walkthrough | Tutorial ch. 8 |
| [hook-one-shot](/guides/hook-one-shot) | Single-batch `cli` runs (`BATCH_COUNT=1`) | [hooks-tutorial](/guides/hooks-tutorial) |
| [templates-tutorial](/guides/templates-tutorial) | Write Go `.tpl` job files (syntax + KV helpers) | Tutorial ch. 6 |
| [prometheus](/guides/prometheus) | `_prometheus/` scrape, alerts, runbooks, dashboards | Tutorial ch. 8 |
| [worker-reboot](/guides/worker-reboot) | Host OS reboot without losing catalog state | Tutorial ch. 8 |
| [cli-and-server-workflows](/guides/cli-and-server-workflows) | After a local deploy: `kive push` / server | Tutorial ch. 6 |
| [bucket-promotion](/guides/bucket-promotion) | Server-only env layers: soak, schedule, force promote | [server](/reference/cli/server/#bucket-layer-promotion) |
| [failure-webhooks](/guides/failure-webhooks) | Server-only failure notify (server default + per-bucket) | [server](/reference/cli/server/) |
