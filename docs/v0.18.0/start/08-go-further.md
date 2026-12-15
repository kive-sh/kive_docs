---
title: 8. Go further
---
<!--
Copyright 2025 Kiruba Sankar Swaminathan. All rights reserved.
This documentation is not open source. It is published at https://kive.sh.
Documentation source is not covered by the public-domain dedication.
-->


**Goal:** Know which **Guide** or **Reference** page to open for common tasks after the tutorial.

**Prerequisites:** Chapters [1](/start/01-introduction) through [7](/start/07-placement).

You have a working bucket, a `hello` job, and understand build vs deploy. Use the tables below to continue.

After `hello`, try a [reference stack](/guides/reference-stacks) — Compose API, systemd service, or Prometheus — from the public `examples/` tree.

---

## By task

| I want to… | Start with | Then lookup |
|------------|------------|-------------|
| Import a job zip into the workspace | [Reference: edit — job zip import](/reference/cli/edit#job-zip-import) | [job create](/reference/cli/job) |
| Copy a Compose / systemd / Prometheus starter | [Guide: reference stacks](/guides/reference-stacks) | [job create `--runtime`](/reference/cli/job) |
| Prepare a new worker host | [Guide: prepare a worker](/guides/prepare-worker) | [Reference: worker](/reference/cli/worker) |
| Roll out one node at a time | [Guide: rolling deploy](/guides/rolling-deploy) | [Reference: deploy](/reference/cli/deploy) |
| Stop a node for maintenance | [Guide: disable and drain](/guides/disable-and-drain) | [Reference: build](/reference/cli/build) |
| Fix a skipped or failed deploy | [Guide: debugging deploy](/guides/debugging-deploy) | [Reference: logging](/reference/observability/logging) |
| Run `start` / `stop` / `restart` manually | [Guide: day-2 ops](/guides/day-2-ops) | [Reference: job](/reference/cli/job) |
| Run a script at deploy time | [Guide: hooks tutorial](/guides/hooks-tutorial) | [Reference: hook API](/reference/hook-api) |
| Push config with `.tpl` files | [Guide: Go templates](/guides/templates-tutorial) | [Reference: templates](/reference/templates) |
| Add TLS to a job | [Reference: certs](/reference/certs) | [Reference: manifest](/reference/manifest) |
| Wire Prometheus scraping | [Guide: prometheus](/guides/prometheus) | [Reference: manifest](/reference/manifest) |
| Deploy job B after job A | [Reference: deployment sequence](/reference/deployment-sequence) | [Reference: manifest](/reference/manifest) |
| Choose CLI host vs server push | [Guide: CLI and server workflows](/guides/cli-and-server-workflows) | [Reference: push](/reference/cli/push) |
| Run a multi-bucket ops UI / API | [Reference: server](/reference/cli/server) | [Guide: day-2 ops](/guides/day-2-ops#operate-a-server-managed-bucket) |
| Push local source to a server bucket | [Guide: CLI and server workflows](/guides/cli-and-server-workflows) | [Reference: push](/reference/cli/push) |
| Promote workspace across env buckets | [Guide: bucket promotion](/guides/bucket-promotion) | [Reference: server](/reference/cli/server/#bucket-layer-promotion) |
| Alert on failed server runs | [Guide: failure webhooks](/guides/failure-webhooks) | [Reference: server](/reference/cli/server/) |
| Look up any CLI flag | [Reference: commands](/reference/cli/commands) | — |
| Look up a manifest field | [Reference: manifest](/reference/manifest) | — |

---

## Three tiers (reminder)

| Tier | Use when |
|------|----------|
| **Tutorial** ([start/](/start/)) | Learning kive — read in order |
| **Guides** ([guides/](/guides/)) | You know basics; need one workflow |
| **Reference** ([reference/](/reference/)) | Flags, schemas, KV keys |

---

## Appendix pages

| Page | Use when |
|------|----------|
| [Concepts (glossary)](/start/concepts) | Quick term lookup |
| [Overview (checklist)](/start/overview) | Full capability map |

---

## What you learned

- Day-2 work lives in **Guides**; schemas and flags live in **Reference**
- The tutorial covered: init, workers, jobs, build, deploy, placement
- You can re-read [Chapter 2](/start/02-first-deploy) as a minimal recipe anytime

---

## Next

Pick a row from the task table above, or browse [Guides index](/guides/) and [Reference index](/reference/).
