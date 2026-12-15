---
title: Concepts (glossary)
---
<!--
Copyright 2025 Kiruba Sankar Swaminathan. All rights reserved.
This documentation is not open source. It is published at https://kive.sh.
Documentation source is not covered by the public-domain dedication.
-->


One-line definitions. For teaching, read the [tutorial](/start/) in order. For depth, see [Reference](/reference/).

| Term | Meaning |
|------|---------|
| **Bucket** | One kive project directory (`kive init`); holds workspace, catalog, secrets |
| **Worker** | Cluster node — SSH target in `workspace/workers.conf` |
| **Job** | Deployable unit under `workspace/jobs/<name>/` (manifest + Makefile + files) |
| **Allocation** | Binding of one job on one worker; created at build |
| **Build** | Sync workspace → `kive.db`; validate; no deploy to workers |
| **Deploy** | Rsync job trees to workers; run Makefile lifecycle |
| **Push** | Upload local source to a `kive server` bucket; CLI always requests server build; `--server-deploy` also deploys |
| **Server root** | Directory that contains managed bucket subdirectories named by 6-char `bucket_id`; not itself a bucket |
| **Source revision** | Immutable pushed source snapshot under `.kive/source-revisions/` (`current` / `last_successful`); optional `--label` is an overall version alias unique per bucket |
| **Selector** | Label list in manifest; worker must have every label |
| **Label** | Tag on a worker; `worker` is added automatically. Distinct from a source-revision `--label` (overall version) |
| **Active allocation** | `disabled=0` and `removed=0`; receives deploy lifecycle |
| **CLI host** | Machine where you run `kive` commands |
| **Workspace** | `workspace/` — source of truth you edit in git |
| **Catalog** | `data/kive.db` — workers, jobs, allocations, hashes |

---

## Where to read more

| Term cluster | Tutorial chapter | Reference |
|--------------|------------------|-----------|
| Bucket, workspace | [ch. 4](/start/04-project-files) | [configuration](/reference/configuration) |
| Worker, labels | [ch. 2](/start/02-first-deploy), [ch. 7](/start/07-placement) | [cli/worker](/reference/cli/worker) |
| Job, Makefile | [ch. 2](/start/02-first-deploy) | [manifest](/reference/manifest) |
| Allocation, placement | [ch. 3](/start/03-the-model), [ch. 7](/start/07-placement) | [resources-and-placement](/reference/resources-and-placement) |
| Build | [ch. 5](/start/05-build) | [cli/build](/reference/cli/build) |
| Deploy | [ch. 6](/start/06-deploy-and-changes) | [cli/deploy](/reference/cli/deploy) |
| Push, server | [CLI and server workflows](/guides/cli-and-server-workflows) | [cli/push](/reference/cli/push), [cli/server](/reference/cli/server) |
| Bucket promotion | [Bucket promotion](/guides/bucket-promotion) | [cli/server](/reference/cli/server/#bucket-layer-promotion) |
| Failure webhooks | [Failure webhooks](/guides/failure-webhooks) | [cli/server](/reference/cli/server/) |
| KV, templates, hooks | [ch. 8](/start/08-go-further) | [templates-tutorial](/guides/templates-tutorial), [kv/namespaces](/reference/kv/namespaces), [hook-api](/reference/hook-api) |

Feature checklist: [overview](/start/overview).
