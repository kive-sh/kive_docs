---
title: "Tutorial: Go templates (`.tpl`)"
---
<!--
Copyright 2025 Kiruba Sankar Swaminathan. All rights reserved.
This documentation is not open source. It is published at https://kive.sh.
Documentation source is not covered by the public-domain dedication.
-->


Files ending in **`.tpl`** under `workspace/jobs/<job>/` are rendered with Go **`text/template`** during **deploy staging**. The `.tpl` suffix is stripped on output (`config.json.tpl` → `config.json`). Each active allocation gets its own render pass with that worker’s KV and version context.

This is **not** the bucket **`templates/`** directory (job scaffolds for `kive job create --job-template`). For suffix forms (`.bt`, `.tpl.bt`) and the full function table, see [templates](/reference/templates).

**When to use:** per-worker or per-version config (Compose, env files, nginx/haproxy, app JSON) fed from KV or allocation fields.

Prerequisites: [Deploy and changes](/start/06-deploy-and-changes) · Deep dive: [templates](/reference/templates) · KV: [namespaces](/reference/kv/namespaces)

---

## Step 1 — What gets rendered

| Form | Example | When |
|------|---------|------|
| `.tpl` | `config.json.tpl` | Deploy staging → plain file |
| `.bt` | `config.json.bt` | Materialize: replace `[[job_name]]`, `[[bucket_id]]`, `[[job_id]]`, `[[kive_git_hash]]` |
| `.tpl.bt` | `config.json.tpl.bt` | Materialize → `.tpl`, then Go render |
| Plain | `config.json` | Copied as-is |

Use **`.tpl.bt`** when both are needed — **`.bt.tpl` is invalid**. Build rejects two sources for the same output path.

Source `.tpl` files stay in SQLite and the staging tree; **rsync excludes `jobs/**/*.tpl`**, so workers only receive the rendered plain files.

---

## Step 2 — Minimal first template

Create **`workspace/jobs/api/config.env.tpl`** (or rename an existing plain file and add actions):

```text
JOB={{ .Job }}
WORKER={{ .WorkerIP }}
VERSION={{ .NewVersion }}
BUCKET={{ .BucketID }}
```

Then:

```bash
kive build
kive deploy
```

Inspect the staged render on the CLI host (before or after a successful stage):

```bash
# tmp/workers/<worker-ip>/jobs/api/config.env
cat tmp/workers/*/jobs/api/config.env
```

You should see the job name, that worker’s IP, the target version, and the bucket id — not the `{{ … }}` actions.

Useful dot fields: `.Job`, `.WorkerIP`, `.WorkerID`, `.BucketID`, `.AllocationID`, `.CurrentVersion`, `.NewVersion`, `.CurrentMajorVersion`, `.NewMajorVersion`, `.Labels`, `.Generation`, `.BucketPath`, `.JobPath`, `.Rootless`, `.SecretDir`. Full table: [templates — template data](/reference/templates#template-data-dot-context).

---

## Step 3 — Go template syntax (Kive-focused)

Kive uses standard Go **`text/template`**. Actions sit in `{{ … }}`. Everything outside is copied literally.

### Actions and whitespace

```text
Hello {{ .Job }}
{{- /* trim spaces left of the action */ -}}
{{ .WorkerIP -}}
```

A minus next to the braces (`{{-` or `-}}`) trims adjacent whitespace. Useful in YAML/JSON so you do not leave blank lines.

### Pipelines

The result of one call can feed the next:

```text
{{ get "vars/job/api" "name" 0 | upper }}
{{ int (get "vars/job/api" "replicas" 0) | add 1 }}
```

### Conditionals

```text
{{ if eq .NewMajorVersion .CurrentMajorVersion -}}
same major
{{- else -}}
major bump to {{ .NewMajorVersion }}
{{- end }}
```

Comparisons: `eq`, `ne`, `lt`, `le`, `gt`, `ge`. Logic: `and`, `or`, `not`. Empty string, `0`, `false`, and nil are falsey in `if`.

`with` sets the dot inside the block:

```text
{{ with getOptional "vars/job/api" "feature_flag" 0 -}}
feature={{ . }}
{{- end }}
```

### Range and variables

```text
{{ range .Labels -}}
label={{ . }}
{{ end -}}

{{ range $i, $host := split (getJob "workers") "," -}}
{{ $i }}={{ $host }}
{{ end -}}

{{ $port := get "kive/bucket" "api_http_port" 0 -}}
listen={{ $port }}
```

`keys` returns a slice of KV keys for `range`.

### Formatting and nested templates

```text
{{ printf "%s:%s" .WorkerIP (get "kive/bucket" "api_http_port" 0) }}

{{ define "hostPort" -}}
{{ .WorkerIP }}:{{ .Port }}
{{- end }}
```

For a full `define` / `template` memory-sizing example, see [templates — memory sizing](/reference/templates#memory-sizing-postgres-style).

Built-ins you will use often: `printf`, `len`, `index`, `range`, `if`, `with`, `define`, `template`.

---

## Step 4 — KV helpers

Prefer short helpers over long namespace paths when they fit:

| Helper | Meaning |
|--------|---------|
| `get "ns" "key" 0` | Required; **panics** if missing or namespace disallowed |
| `getOptional "ns" "key" 0` | Same ACL; returns `""` if missing |
| `getJob "key"` | `kive/job/<this job>` |
| `getJobOptional "key"` | Optional job KV |
| `getJobWorker "key"` | `kive/job/<job>/worker/<.WorkerIP>` |
| `getWorker "key"` | `kive/worker/<.WorkerIP>` |
| `getSecret "key" 0` | `secrets/job/<job>`; version `0` is current, `-1` is the prior value |

```text
cluster={{ get "vars/bucket/job/api" "cluster_name" 0 }}
workers={{ getJobOptional "workers" }}
password={{ getSecret "db_password" 0 }}
```

Populate build-time vars via **`vars.conf`** / **`bucket.jobs*.conf`**, or write KV in **`post_build`**. Values written in **`pre_deploy`** are **not** visible to `.tpl` rendering on the **same** deploy (staging runs earlier). Details: [templates](/reference/templates) · [hook-api](/reference/hook-api).

Allowed namespaces are job-scoped; a disallowed namespace panics even for optional getters. See [KV persistence](/reference/kv/persistence#who-can-read-which-namespaces).

---

## Step 5 — Common patterns

### Docker Compose

`kive job create <job> --runtime=compose` scaffolds **`docker-compose.yml.tpl`**. The harden helper is always merged.

```yaml
x-harden-helper: &harden-helper
  read_only: true
  security_opt:
    - no-new-privileges:true

services:
  app:
    <<: *harden-helper
    image: myapp:{{ .NewVersion }}
    environment:
      WORKER_IP: "{{ .WorkerIP }}"
```

### App config / env

```json
{
  "listen": "{{ get "kive/bucket" "api_http_port" 0 }}",
  "peers": "{{ getJobOptional "workers" }}",
  "hostname": "{{ getWorker "hostname" }}"
}
```

### Prometheus

- Job **`_prometheus/scrape.yaml.tpl`**: rendered at **build** with a **smaller** func map (no `.WorkerIP`, no `scrapeConfigs`). See [prometheus](/guides/prometheus).
- Prometheus server **`prometheus.yml.tpl`**: use **`{{ scrapeConfigs }}`** and **`{{ ruleFiles }}`** at **deploy**. Reference: [templates — Prometheus](/reference/templates#prometheus-scrape-configs).

---

## Step 6 — Verify and debug

1. After **`kive deploy`**, open staged files under `tmp/workers/<ip>/jobs/<job>/` and confirm `.tpl` sources are gone from the rsynced tree on the worker.
2. If staging panics on a missing key or namespace:

```bash
kive cat kv --jobs api
kive cat kv get vars/job/api mykey
```

| Symptom | Fix |
|---------|-----|
| Key not found | Add `vars.conf` / `bucket.jobs*.conf`, or write KV in **`post_build`**; use `getOptional` when empty is OK |
| Namespace not available | Job cannot read that NS — check [KV persistence](/reference/kv/persistence#who-can-read-which-namespaces) |
| Stale after hook | Do not rely on **`pre_deploy`** for same-deploy `.tpl`; use **`post_build`** or build-time vars |

More: [debugging deploy — template / KV errors](/guides/debugging-deploy#template--kv-errors-during-stage).

---

## Related

- [Reference: templates](/reference/templates) — forms, full func map, scrape vs deploy parity
- [KV namespaces](/reference/kv/namespaces)
- [Hooks tutorial](/guides/hooks-tutorial) — writing secrets/vars that templates read
- [Prometheus](/guides/prometheus) — `scrape.yaml.tpl` and `scrapeConfigs`
