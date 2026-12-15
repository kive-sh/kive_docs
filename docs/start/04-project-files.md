---
title: 4. Project files
---
<!--
Copyright 2025 Kiruba Sankar Swaminathan. All rights reserved.
This documentation is not open source. It is published at https://kive.sh.
Documentation source is not covered by the public-domain dedication.
-->


**Goal:** Know which files you edit, which kive generates, and where the `hello` job lives in the tree.

**Prerequisites:** [Chapter 3 — The model](/start/03-the-model).

---

## Bucket layout

```text
./                          # bucket root — kive finds this via kive.conf / data/kive.db
├── kive.conf              # SSH user, key, optional env selector
├── data/kive.db           # catalog (output of build — do not edit by hand)
├── workspace/              # source of truth you edit (git)
│   ├── workers.conf
│   └── jobs/hello/
│       ├── job.conf
│       └── Makefile
├── secrets/                # SSH private key, CA, KV encryption key
└── logs/                   # kive command logs
```

Two directories are not part of `kive init` and appear only when something needs
them: **`tmp/`** is scratch that commands create and remove again (deploy
staging lives there while a command runs), and **`templates/`** exists only if
you add job templates for [`kive job create --job-template`](/reference/cli/job).

You can run **`kive`** from a subdirectory of the bucket, or set **`BUCKET_ROOT`** to the bucket path. See [configuration](/reference/configuration).

**Rule:** if it is under **`workspace/`**, you change it and run **`kive build`**. Worker runtime dirs (`data/`, `logs/` on the worker) are created by your Makefile, not checked into workspace.

Hand-edit these files after `kive init`. A local loopback UI (`kive edit`) is also available. See [`kive edit`](/reference/cli/edit).

---

## What you edit vs what kive owns

| Path | You edit? | Purpose |
|------|-----------|---------|
| `workspace/` | **Yes** (git) | Workers, jobs, optional `disabled.conf` |
| `kive.conf` | **Yes** | SSH settings, environment selector |
| `workspace/bucket.conf` | **Yes** | Port pool, cert TTL / renewal, bucket vars |
| `workspace/bucket.jobs.conf` | **Yes** | Per-job CPU/memory reservations (empty until you fill it in) |
| `workspace/apps.conf` | **Yes** | Application client certificates for off-worker clients (`kive build` signs them; use `kive cat connect --app <name>` for snippet filenames) |
| `secrets/` | **Carefully** | Keys — usually not in git |
| `data/kive.db` | **No** | SQLite catalog from **build** |
| `logs/` | **No** | Command logs |
| `tmp/` | **No** | Scratch staging; created per command and removed after |
| `templates/` | **Yes**, if you use it | Optional job templates; not created by `init` |

---

## `kive.conf` essentials

```text
ssh {
  user("agent");
  key("worker.key");
};
ssh {
  use_sudo(false);
};
```

Full options: [Reference: configuration](/reference/configuration).

---

## Build vs deploy (two phases)

```mermaid
flowchart LR
  ws[workspace] -->|kive build| db[kive.db on CLI host]
  db -->|kive deploy| worker["worker /opt/kive/..."]
```

- **Build** validates and records intent — no SSH to workers (except hook scripts on the CLI host).
- **Deploy** reads the catalog and pushes to workers.

This lets you catch placement and resource errors before touching production hosts.

---

## Optional workspace files (later)

| File | Purpose |
|------|---------|
| `workspace/disabled.conf` | Drain nodes or jobs without deleting definitions |
| `workspace/jobs/<job>/vars.conf` | Stable job app config → KV `vars/bucket/job/<job>` at build |
| `workspace/jobs/<job>/_prometheus/` | Optional scrape, alerts, runbooks, dashboards — [prometheus](/guides/prometheus) |

You do not need these for the `hello` tutorial. Fill in **`bucket.jobs.conf`** when jobs need explicit CPU/memory reservations. See [vars.conf](/reference/configuration#workspacejobsjobvars-conf-optional) for format and merge with `bucket.jobs*.conf`.

### Application clients (`workspace/apps.conf`)

Declare off-worker clients that need a signed client certificate (for example a CLI host). Edit the file, then run **`kive build`**:

```text
app cli {
  pkcs8(true);
};
```

Certificates are stored under the `kive/app/<name>` KV namespace. **`kive cat connect --app cli`** fills `<app>` placeholders in connect snippets with certificate filenames.

## Optional server-push files (later)

When shipping source with **`kive push`**, you may also put block conf at the **bucket root** (next to `kive.conf`):

| File | Purpose |
|------|---------|
| `promotion.conf` | Env-layer promote between server buckets — [bucket promotion](/guides/bucket-promotion/) |
| `webhook.conf` | Per-bucket run notify override — [run webhooks](/guides/failure-webhooks/) |
| `push.conf` | Local target `server` URL + `bucket_id` for `kive push` (not uploaded) — [push](/reference/cli/push/) |

```text
# promotion.conf
promotion {
  enabled(true);
  source_bucket_id("k7m2p9");
  soak(24);
  soak_unit("hours");
  selection("latest");
};
```

```text
# webhook.conf
webhook {
  url("https://hooks.example/kive/prod");
  timeout("10s");
  retry(2);
  events("run.failed");
};
```

Conf examples and fields: [configuration](/reference/configuration/#promotionconf-and-webhookconf-bucket-root-server-only).

---

## What you learned

- **`workspace/`** is what you commit; **`kive.db`** is generated by build
- **`kive.conf`** and **`secrets/`** configure SSH from the CLI host
- **Build** is local; **deploy** reaches workers

---

## Next

[Chapter 5 — Build](/start/05-build): run build deliberately and read the catalog.
