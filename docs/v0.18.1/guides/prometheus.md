---
title: "Prometheus monitoring (`_prometheus/`)"
---
<!--
Copyright 2025 Kiruba Sankar Swaminathan. All rights reserved.
This documentation is not open source. It is published at https://kive.sh.
Documentation source is not covered by the public-domain dedication.
-->


Jobs opt in to monitoring by adding a **`_prometheus/`** folder under `workspace/jobs/<job>/`. Each subfolder or file is optional: scrape config, alerts, runbooks, and dashboards are independent.

Stand up a **prometheus server job** first (`prometheus.yml` or `prometheus.yml.tpl`). Without it, scrape configs are not written to KV; Markdown dashboards still compile. Kive **build** validates packs, stores files in `job_files`, and writes **scrape configs only** to KV (`kive/prometheus/*`). Deploy of the prometheus job assembles alert rules and renders config; runbooks and dashboard plugins (Markdown charts, JS tables) are served from the catalog by the **kive server** UI.

Related: [build.md](/reference/cli/build) · [deploy.md](/reference/cli/deploy) · [templates.md](/reference/templates) · [health-check.md](/reference/cli/health-check) · [prepare-worker](/guides/prepare-worker)

```mermaid
flowchart LR
  copy["Copy kive_prometheus job"] --> build["kive build"]
  pack["App _prometheus pack"] --> build
  build --> deployApp["deploy app jobs"]
  deployApp --> deployProm["deploy kive_prometheus"]
  deployProm --> verify["targets up / cat prometheus"]
```

---

## Set up Prometheus

Without a prometheus server job, `_prometheus/` on app jobs is skipped at build (invalid scrape pairs are not rejected) and scrape KV is cleared. Use the Compose example under [`examples/prometheus/`](https://github.com/kive-sh/kive/tree/main/examples/prometheus). Prefer **`.tpl`** files.

### Prerequisites

- Tutorial through [first deploy](/start/02-first-deploy) (workers, `kive build` / `kive deploy`)
- At least one worker labeled **`worker`** (or a dedicated **`kive_prometheus`** label if you set selectors that way)
- Docker Engine + Compose plugin on that worker — [prepare a worker](/guides/prepare-worker)
- Workers: SSH user, trust, and packages as in that guide

### Step 1 — Copy the kive_prometheus job

```bash
cp -R examples/prometheus/kive_prometheus workspace/jobs/kive_prometheus
```

```text
workspace/jobs/kive_prometheus/
├── job.conf
├── Makefile
├── config.env.tpl
├── docker-compose.yml.tpl
└── prometheus.yml.tpl          # required: makes this the server job
```

### Step 2 — Manifest

[`examples/prometheus/kive_prometheus/job.conf`](https://github.com/kive-sh/kive/blob/main/examples/prometheus/kive_prometheus/job.conf):

```text
version("1.0.0");
selectors("worker");
resources {
  memory { min("512 mb"); max("1024 mb"); };
  cpu { min("200 mhz"); max("1000 mhz"); };
  ports {
    kive_prometheus_http_port { };
  };
};
```

Without a `bucket.jobs.conf` override, the current reservation is the manifest **min** (512 MB). Optional: `selectors("kive_prometheus")` and label a dedicated worker instead of sharing the `worker` pool.

### Step 3 — `prometheus.yml.tpl`

Embed catalog scrape configs and alert rule files at **deploy**. Do **not** also add a plain `prometheus.yml` — build fails with `ErrInvalidJob` when both exist.

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

{{ ruleFiles }}

scrape_configs:
  - job_name: prometheus
    sample_limit: 5000
    body_size_limit: 10MB
    static_configs:
      - targets: ['127.0.0.1:9090']
{{ scrapeConfigs }}
```

`{{ scrapeConfigs }}` expands `kive:port/*` placeholders using **live allocations and assigned ports** at deploy render time, then injects the YAML fragment. When the catalog or allocation topology changes, redeploy the prometheus job so the rendered hash updates.

`{{ ruleFiles }}` lists every assembled alert file as `rules/<kive_job>/<file>.yaml` (paths relative to `prometheus.yml`) for jobs with ≥1 non-removed allocation. Prefer this over globs.

If you use a glob instead, Prometheus only supports Go **`filepath.Glob`** syntax — **not** `**`. Kive lays out rules as `rules/<job>/<file>.yaml`, so use one `*` per directory level:

```yaml
rule_files:
  - rules/*/*.yaml
```

Inside Docker, mount the rules tree and use absolute paths if you prefer:

```yaml
rule_files:
  - /etc/prometheus/rules/*/*.yaml
```

### Step 4 — Compose and Makefile

[`docker-compose.yml.tpl`](https://github.com/kive-sh/kive/blob/main/examples/prometheus/kive_prometheus/docker-compose.yml.tpl) pins the kive reservation `$M` (`kive/job/kive_prometheus/memory`) as a cgroup limit and sizes Go heap, TSDB, and query caps from the same value:

```yaml
{{- $memMB := int (getJob "memory") -}}
{{- $minMemMB := int (getJob "min_memory_mb") -}}
{{- $goMemMB := max 192 (div (mul $memMB 80) 100) -}}
{{- $retentionMB := max 256 (div $memMB 2) -}}
services:
  prometheus:
    image: prom/prometheus:v2.54.1
    restart: unless-stopped
    stop_grace_period: 30s
    ports:
      - "{{ get "kive/bucket" "kive_prometheus_http_port" 0 }}:9090"
    mem_limit: {{ $memMB }}m
    mem_reservation: {{ $minMemMB }}m
    environment:
      GOMEMLIMIT: {{ $goMemMB }}MiB
    deploy:
      resources:
        limits:
          memory: {{ $memMB }}m
        reservations:
          memory: {{ $minMemMB }}m
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - ./rules:/etc/prometheus/rules:ro
      - prometheus_data:/prometheus
    command:
      - --config.file=/etc/prometheus/prometheus.yml
      - --storage.tsdb.path=/prometheus
      - --storage.tsdb.retention.time=15d
      - --storage.tsdb.retention.size={{ $retentionMB }}MB
      - --storage.tsdb.wal-compression
      - --query.max-samples={{ mul $memMB 5000 }}
      - --query.max-concurrency=4
      - --query.timeout=30s
      - --web.enable-lifecycle

volumes:
  prometheus_data:
```

`--web.enable-lifecycle` lets Prometheus reload after deploy. Optional later for cert metrics: `--web.enable-remote-write-receiver` — see [Certificate alerts](#certificate-alerts).

#### Memory budget

Kive reservations are placement validation only; Compose must apply them. The example does that from `$M`:

| Area | What | Source / formula |
|------|------|------------------|
| **Memory budget** | Cgroup + Go heap from kive reservation `$M` | Manifest min, or `job kive_prometheus { memory("…"); }` in `bucket.jobs.conf` → KV `memory` (MB) |
| **mem_limit** | Hard cgroup ceil | `$M` |
| **mem_reservation** | Soft reserve | `min_memory_mb` (512) |
| **GOMEMLIMIT** | Go GC before cgroup kill | `max(192, ⌊0.80×$M⌋)` — must stay below `mem_limit` |
| **retention.size** | TSDB disk + mmap RSS cap | `max(256, ⌊$M/2⌋)` MB |
| **query.max-samples** | PromQL RAM cap | `5000×$M` (~2.6M at 512 MB) |
| **query.max-concurrency** / **timeout** | Bound concurrent evaluations | `4` / `30s` |
| **Scrape caps** | Bound a runaway target | `sample_limit: 5000`, `body_size_limit: 10MB` on the example self-scrape and `node_exporter` pack |

At the default `$M=512`: `mem_limit` 512m, `GOMEMLIMIT` 409MiB, `retention.size` 256MB. If the container is OOM-killed, confirm `$M` covers the head block plus queries, and that `GOMEMLIMIT` is below `mem_limit`.

To give Prometheus more RAM, raise `resources.memory.max` in `job.conf` (it must stay ≥ the reservation), then set the reservation and redeploy:

```text
job kive_prometheus {
  memory("2048 mb");
};
```

```bash
kive build
kive deploy --jobs kive_prometheus
```

[`config.env.tpl`](https://github.com/kive-sh/kive/blob/main/examples/prometheus/kive_prometheus/config.env.tpl) feeds the Makefile:

```text
PROMETHEUS_PORT={{ get "kive/bucket" "kive_prometheus_http_port" 0 }}
```

The example Makefile `include`s `config.env` and runs `docker compose`. `make test` checks that a `node_exporter` target is **up**.

### Step 5 — First scrape pack (node_exporter)

Copy a job that already ships `_prometheus/` so Prometheus has something to scrape:

```bash
cp -R examples/prometheus/node_exporter workspace/jobs/node_exporter
```

That job declares `node_exporter_metrics_port` in `job.conf`, `_prometheus/scrape.yaml` with `kive:port/node_exporter_metrics_port`, and `_prometheus/alerts/alerts.yaml` (metrics-down alert). Deeper scrape and alert authoring is in [Per-job scrape](#per-job-scrape) and [Alerts and runbooks](#alerts-and-runbooks).

### Step 6 — Label workers and build

Ensure `workspace/workers.conf` labels include `worker` (the example jobs use `selectors("worker")`). Then:

```bash
kive build
kive cat prometheus
kive cat kv get kive/prometheus scrape_jobs
```

Build validates packs and writes scrape KV **only** because the prometheus server job exists.

### Step 7 — Deploy (order)

Deploy both in one pass so allocation ports exist when Prometheus config is rendered:

```bash
kive deploy --jobs node_exporter,kive_prometheus
```

If Prometheus was deployed first, **redeploy it** after app jobs are allocated:

```bash
kive deploy --jobs node_exporter
kive deploy --jobs kive_prometheus
```

After changing any job’s `_prometheus/` or allocations:

```bash
kive build
kive deploy --jobs kive_prometheus
```

### Step 8 — Verify

```bash
kive health_check --jobs node_exporter,kive_prometheus --wait --verbose
kive cat prometheus scrape
kive job run node_exporter --target test
kive job run kive_prometheus --target test
```

Open `http://<worker>:<kive_prometheus_http_port>` (or https when TLS is set). Confirm a `node_exporter` target is **up**.

Kive UI: **Observe → Dashboards** and **Alerts** once `observe.conf` has `prometheus.url` or the allocated prometheus job is discovered. The server auto-writes that file after a successful deploy (and on the next Alerts/Dashboards/Logs request if it is still missing), as well as on server start and after a push that omits the file. Empty `prometheus.url` disables allocation fallback. See [configuration](/reference/configuration).

### Step 9 — Add packs to your own jobs

1. Declare a metrics port in `job.conf` `resources.ports`.
2. Add `_prometheus/scrape.yaml.tpl` (or plain `scrape.yaml` with `kive:job`).
3. Optional: `alerts/*.yaml`, `runbooks/*.md`, `dashboards/*.md` (charts) or `dashboards/*.js` (tables).
4. `kive build`, deploy the app job, then `kive deploy --jobs kive_prometheus`.

See [Per-job scrape](#per-job-scrape), [Alerts and runbooks](#alerts-and-runbooks), [How to set up dashboards](#how-to-set-up-dashboards), and [Dashboard build](#dashboard-build).

### Step 10 (optional) — Cert metrics

Add `--web.enable-remote-write-receiver` next to lifecycle. If the Prometheus UI uses Basic auth, set both `admin_username` and `admin_password` in `secrets/job/kive_prometheus`. Full detail: [Certificate alerts](#certificate-alerts).

### Hand-rolled (no example copy)

Create the same files from scratch. **Option B:** a static `prometheus.yml` with **no** `prometheus.yml.tpl` — copied as-is with no kive injection. Use for fully manual setups. **Do not define both.**

---

## Templating (`.tpl` vs `.bt`)

| Form | When to use |
|------|-------------|
| **Plain** | Fixed job (`scrape.yaml`, `alerts/*.yaml`, `dashboards/*.md`) |
| **`.tpl`** | Default templating. Scrape: `scrape.yaml.tpl` at **build** with `{{ .Job }}`. Prometheus server: `prometheus.yml.tpl`, `docker-compose.yml.tpl`. Prefer `{{ .Job }}` / `kive:job` so the pack follows the folder name without `.bt`. |
| **`.bt`** | **Only** for cloneable job templates under `templates/` (`kive job create <name> --job-template=…`). `[[job_name]]` is rewritten when the job is materialized. Do not use `.bt` on a job that already has a fixed folder name. |

Alerts have **no** `.yaml.tpl` renderer (accepted names: `.yaml` / `.yml` / `.yaml.bt` / `.yml.bt`). For a named job, write plain YAML. For a cloneable template, use `.yaml.bt` — that is the one place `.bt` is required in `_prometheus/`.

Dashboards: Observe loads **`.md` (charts)** and **`.js` (tables / libs)** — flat. Use **`job`** / `kiveJobSelector(job)` instead of a hardcoded job constant. Nested paths are not hub plugins.

`{{ $labels.instance }}` in alert annotations is **Prometheus** templating, not kive `.tpl`. Keep it; do not confuse it with `{{ .Job }}`.

Full `.tpl` / `.bt` suffix rules: [templates](/reference/templates).

---

## Prerequisites (build and catalog)

| Requirement | Effect |
|-------------|--------|
| **Prometheus server job** in workspace (`prometheus.yml` or `prometheus.yml.tpl`) | Enables `_prometheus/` **validation** and scrape **KV** at build; enables deploy-time assembly (rules, `{{ scrapeConfigs }}`) |
| No prometheus server job | `_prometheus/` on app jobs is **ignored** at build (invalid scrape.yaml + scrape.yaml.tpl pairs are not rejected); scrape KV is cleared |
| Active allocations (for `kive:port/*` scrape targets) | Job appears in aggregate **`scrape_jobs`** / **`scrape_configs`**; without active allocations the job is omitted from aggregate KV but **`scrape/<job>`** per-job KV is still written |
| Literal `host:port` scrape targets | No active allocations required — job always included in scrape catalog |

Nothing in `_prometheus/` is required on any job. A job may ship scrape only, alerts only, runbooks only, dashboards only, or any combination.

---

## Per-job layout

```text
workspace/jobs/<job>/
├── job.conf                          # resources.ports for metrics
└── _prometheus/                      # host-local; not rsynced
    ├── scrape.yaml.tpl               # preferred; XOR scrape.yaml
    ├── alerts/
    │   └── availability.yaml         # plain YAML for a named job
    ├── runbooks/
    │   └── ApiDown.md                # slug = annotations.runbook
    └── dashboards/
        ├── metrics.js                # kind: "lib" — use job from the host
        ├── overview.md               # kind: list (hub charts)
        ├── ensemble.js               # kind: list (hub table)
        └── node_detail.md            # kind: detail
```

| Path | Purpose |
|------|---------|
| `_prometheus/scrape.yaml` | YAML **array** of Prometheus `scrape_config` items |
| `_prometheus/scrape.yaml.tpl` | Preferred; rendered at **build** (see below) |
| `_prometheus/scrape.yml` / `scrape.yml.tpl` | Accepted aliases of `scrape.yaml` / `scrape.yaml.tpl`; define only one scrape source |
| `_prometheus/alerts/*.yaml` | Alerting rule groups (multiple files OK) |
| `_prometheus/alerts/*.yaml.bt` | Job templates only (`[[job_name]]`) |
| `_prometheus/runbooks/*.md` | Runbooks linked from alert `annotations.runbook` (kive UI) |
| `_prometheus/dashboards/*.md` | Observe chart pages (Markdown + Plot) |
| `_prometheus/dashboards/*.js` | Observe table plugins and `kind: lib` helpers |
| `_prometheus/dashboards/**` | Other files are stored in `job_files`; Observe ignores them |

**Not synced to workers** — `_prometheus/` is a host-local **`_`**-prefixed job directory: excluded from deploy rsync (same rule as `_hooks` and any other `_*/` folder) and omitted from the allocation content hash. Build copies content into **`job_files`**. Deploy assembles alerts and expanded scrape config when staging the **prometheus** job; runbooks and dashboard plugins (Markdown charts, JS tables) are served from the catalog by kive.

```mermaid
flowchart LR
  jobPack["_prometheus on app job"] --> build["kive build"]
  build --> jobFiles["job_files"]
  build --> scrapeKV["KV scrape catalog"]
  jobFiles --> assemble["deploy prometheus job"]
  scrapeKV --> assemble
  assemble --> rules["rules/job/*.yaml"]
  assemble --> yml["prometheus.yml scrapeConfigs"]
  jobFiles --> ui["Observe Dashboards and Alerts UI"]
```

---

## Per-job scrape

Root is a YAML array. Each element uses the same fields as [Prometheus scrape_config](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#scrape_config). Empty file or empty array fails build. **`job_name` is required** and **must be unique across the whole bucket** after `kive:job` expansion. Multiple scrape jobs per kive job are allowed (separate array entries). Service discovery configs (`*_sd_configs`) are **not** supported — use `static_configs` with kive placeholders.

Declare the metrics port in `job.conf` first:

```text
version("1.0.0");
selectors("worker");
resources {
  memory { min("64 mb"); max("256 mb"); };
  cpu { min("100 mhz"); max("500 mhz"); };
  ports {
    node_exporter_metrics_port { };
  };
};
```

`<port_key>` in `kive:port/<port_key>` must exist in `manifest.resources.ports`.

### Preferred: `scrape.yaml.tpl`

Use **`scrape.yaml.tpl`** instead of **`scrape.yaml`** when you need Go templates at build time. **Do not define both.**

Rendered during **`kive build`** (after job KV is synced). Dot fields: **`.Job`**, **`.CurrentVersion`**, **`.NewVersion`** only. Functions: **`get`**, **`getJob`**, **`getJobOptional`**, **`getSecret`**, **`keys`**, plus **`split`** / **`upper`** / **`lower`** / **`join`**, **`add`** / **`sub`** / **`mul`** / **`div`**, **`int`**. Not available: **`getOptional`**, worker getters, **`trim`**, **`min`** / **`max`**, **`scrapeConfigs`**, **`ruleFiles`**, or per-allocation fields such as **`{{ .WorkerIP }}`**. Use **`kive:port/*`** for targets. Full deploy vs scrape table: [templates](/reference/templates#template-functions).

```yaml
# _prometheus/scrape.yaml.tpl
- job_name: {{ .Job }}
  metrics_path: /metrics
  scheme: http
  static_configs:
    - targets:
        - kive:port/{{ .Job }}_port_metrics
      labels:
        kive_job: {{ .Job }}
```

Build stores the **rendered YAML** (with `kive:port/*` and `kive:job` still unexpanded) in KV. Deploy expands placeholders when rendering `{{ scrapeConfigs }}`.

Relabel example (Prometheus RE2 has no lookahead — use a temporary marker label). From `tests/zookeeper/_prometheus/scrape.yaml.tpl`:

```yaml
- job_name: kive:job
  metrics_path: /metrics
  scheme: http
  static_configs:
    - targets:
        - kive:port/{{ .Job }}_port_metrics
      labels:
        kive_job: kive:job
  metric_relabel_configs:
    - source_labels: [__name__]
      regex: 'up'
      target_label: __tmp_skip_prefix
      replacement: '1'
    - source_labels: [__name__]
      regex: 'zookeeper_.+'
      target_label: __tmp_skip_prefix
      replacement: '1'
    - source_labels: [__name__, __tmp_skip_prefix]
      regex: '(.+);'
      target_label: __name__
      replacement: 'zookeeper_${1}'
    - regex: '__tmp_skip_prefix'
      action: labeldrop
```

### Portable without templates: `kive:job`

Use **`kive:job`** in plain `scrape.yaml` instead of repeating the kive job name for `job_name` and label values. Build stores the resolved name in **`kive/job/<job>/job_name`** KV:

```yaml
- job_name: kive:job
  static_configs:
    - targets:
        - kive:port/api_metrics_port
      labels:
        kive_job: kive:job
```

```bash
kive cat kv get kive/job/api job_name
```

### Missing scrape file

When a job has no `scrape.yaml`, `scrape.yml`, or `.tpl` form, build synthesizes one scrape item per manifest port whose name ends with `_metrics` (for example `zookeeper_port_metrics`). `api_metrics_port` does not match. The generated item uses `scheme: http`, `metrics_path: /metrics`, and `kive:port/<port>`.

One matching port uses `job_name: kive:job`. Several matching ports use the port key as `job_name` so Prometheus job names stay unique. `kive_job` is the kive job in either case.

An authored scrape file replaces this fallback entirely. HTTPS, authentication, and metric relabel still need that file.

### Minimal plain `scrape.yaml`

From [`examples/prometheus/node_exporter/_prometheus/scrape.yaml`](https://github.com/kive-sh/kive/blob/main/examples/prometheus/node_exporter/_prometheus/scrape.yaml):

```yaml
- job_name: node_exporter
  metrics_path: /metrics
  sample_limit: 5000
  body_size_limit: 10MB
  static_configs:
    - targets:
        - kive:port/node_exporter_metrics_port
      labels:
        kive_job: node_exporter
```

Scrape configs often use **`scheme: http`** for in-cluster metrics. For **HTTPS remote write** of cert expiry gauges (TLS + optional Basic auth + `secrets/ca-trust.crt`), see [Certificate alerts](#certificate-alerts) and [certs.md](/reference/certs#prometheus-metrics-optional).

### Dynamic targets (`kive:port/*`)

Use placeholders where worker IPs and assigned ports are not known at commit time:

| Target | Expands to |
|--------|------------|
| `kive:port/<port_key>` | Every **active allocation** → `<worker_ip>:<assigned_port>` |
| `kive:port/_implicit` | `<job>_metrics_port` → `metrics_port` → sole `*_metrics_port` |
| `kive:port/<port_key>/<worker_ip>` | Single allocation on that worker |
| `kive:job` | Kive job folder name (for `job_name` and `static_configs.labels` values) |

Literal `host:port` targets pass through unchanged.

---

## Alerts and runbooks

Rules stay **authored per job**. Build validates YAML structure, required fields, optional runbook references, and **unique alert names across the whole bucket** (recording rules use `record:` instead of `alert:`).

Each rule must define **`expr`** and exactly one of **`alert`** or **`record`**. Groups must be non-empty and each group needs a **`name`**. Empty alert files fail build.

If `annotations.runbook` is set, `_prometheus/runbooks/<name>.md` must exist. The slug is left on deployed alert rules; the **kive server** Alerts UI links it to the in-app runbook page.

The Alerts **History** tab (`#/buckets/<id>/alerts/history`) lists `pending` / `firing` / `resolved` transitions from ClickHouse `kive.alert_history`. A server sampler records those rows every 15s when Prometheus and ClickHouse are configured; live Alerts stay a Prometheus scrape. The **Analytics** tab (`#/buckets/<id>/alerts/analytics`) summarizes that history over 24 hours, 7 days, and 30 days (`GET /api/buckets/{id}/observe/alerts/analytics`): transition volume, median time to resolve, and up to 100 noisiest alerts. The chart keeps one bar per hour for 24 hours, one bar every 8 hours for 7 days, and one bar per day for 30 days, including empty buckets. The table filters by alert name and pages the list.

Subscribe to **`alert.firing`** and **`alert.resolved`** in bucket `webhook.conf` (or the server-wide webhook file) to POST alert transitions to Slack, PagerDuty, or another HTTP receiver. The sampler emits these only after a successful ClickHouse history insert, so **both** Prometheus and ClickHouse must be configured for the bucket. Pending alerts that clear without ever firing do not emit `alert.resolved`. See [Run webhooks](/guides/failure-webhooks/#alert-events).

**Error-log alerts:** `kive_node_agent` exposes `kive_log_errors_total{source_bucket, source_job}` (error-severity lines shipped to ClickHouse). The observable stack's `error log spike` rule and per-job rules on that metric are ordinary Prometheus alerts — they appear in the Alerts UI, History, Analytics, and alert webhooks like any other rule.

Match scrape labels (`kive_job` or `job`) in PromQL.

### Plain YAML (default)

Smallest real pack — [`examples/prometheus/node_exporter/_prometheus/alerts/alerts.yaml`](https://github.com/kive-sh/kive/blob/main/examples/prometheus/node_exporter/_prometheus/alerts/alerts.yaml):

```yaml
groups:
  - name: node_exporter_availability
    rules:
      - alert: node_exporter_metrics_down
        expr: up{job="node_exporter"} == 0
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "node_exporter metrics down on {{ $labels.instance }}"
```

`{{ $labels.instance }}` is Prometheus annotation templating, not kive `.tpl`.

Alert plus recording rule plus runbook:

```yaml
# _prometheus/alerts/availability.yaml
groups:
  - name: api
    rules:
      - alert: ApiDown
        expr: up{job="api"} == 0
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "API {{ $labels.instance }} down"
          runbook: ApiDown
      - record: api:up:sum
        expr: sum(up{job="api"})
```

### Runbooks

Runbook markdown under **`_prometheus/runbooks/<slug>.md`** is stored in **`job_files`** at build. **`kive server`** renders it in the UI:

| Kive route | Content |
|---------------------|---------|
| `#/buckets/<id>/alerts` | Live firing and pending Prometheus alerts |
| `#/buckets/<id>/alerts/history` | Recorded pending / firing / resolved transitions |
| `#/buckets/<id>/alerts/runbooks` | Index of all catalog runbooks |
| `#/buckets/<id>/alerts/runbooks/<job>/<slug>` | One runbook (GFM markdown → HTML) |

APIs: **`GET /api/buckets/<id>/runbooks`** and **`GET /api/buckets/<id>/runbooks/<job>/<slug>`**.

Link from alert annotations with **`runbook`** (slug matching the markdown basename). Deploy leaves the annotation on the rule YAML. The Alerts UI resolves it to the in-app page (preferring **`kive_job`** / **`job`** labels when the slug exists for that job).

Example (`tests/zookeeper/_prometheus/runbooks/zookeeper_metrics_down.md`):

````markdown
# Zookeeper metrics down

## Alert

- `zookeeper metrics down` — `/metrics` scrape failing for 5 minutes

## Diagnosis

```bash
kive job_command zookeeper command_cluster_status
curl -s http://127.0.0.1:<zookeeper_port_metrics>/metrics | head
```

## Remediation

1. Restart the node: `make -C jobs/zookeeper restart`
2. Verify the metrics port in `kive cat kv get kive/bucket zookeeper_port_metrics`
````

### Job clone only (`.yaml.bt`)

Alert files are **not** Go-templated. If the job comes from a `templates/` scaffold (`kive job create zk --job-template=zookeeper`), use `alerts.yaml.bt` with `[[job_name]]` so names and selectors follow the new folder. Deploy materialize unwraps to `rules/<job>/alerts.yaml` (not `.bt` in `rule_files`). `{{ $labels.* }}` stays for Prometheus.

Do **not** use `.bt` for a job that already has a fixed folder name.

From `tests/zookeeper/_prometheus/alerts/alerts.yaml.bt`:

```yaml
groups:
  - name: [[job_name]]_availability
    rules:
      - alert: [[job_name]] metrics down
        expr: up{kive_job="[[job_name]]"} == 0
        for: 5m
        labels:
          kive_job: [[job_name]]
          severity: critical
        annotations:
          summary: "[{{ $labels.kive_job }}] metrics down on {{ $labels.instance }}"
          description: "prometheus cannot scrape [[job_name]] /metrics on {{ $labels.instance }} for more than 5 minutes"
          runbook: zookeeper_metrics_down
```

---

## How to set up dashboards

**Kive UI (Observe → Dashboards)** loads job pages from `_prometheus/dashboards/` in the catalog. **Charts are Markdown** (`<slug>.md`) compiled at `kive build` into Observe plugins and rendered with Observable Plot. **Tables stay JS** (`<slug>.js`). The platform owns auth, Prometheus URL resolution, crumbs, the time bar, empty states, live reload, and routing.

This section covers files, the plugin contract, table-style list/detail, and routing. For graph pages, read [Dashboard build](#dashboard-build).

### Prerequisites (dashboards)

- Kive: `kive server` with **`features.observe`** on (`features { observe(true); }`; default off). Omitted or `observe(false)` hides Dashboards / Logs / Alerts / Health and returns **404** from dashboard and health APIs.
- Prometheus URL: `observe.conf` `prometheus.url`, or an allocated **prometheus** job (empty `prometheus.url` disables fallback). The file is auto-written after a successful deploy, on server start, after a push that omits it, and on the next Observe API request if it is still missing.
- Catalog: **`kive build`** so pages land in `job_files` (Markdown is compiled; invalid pages fail the build). Dashboards are **not** rsynced to workers; the UI loads them from the catalog.
- Metrics must already be scraped or charts will be empty.

### File rules

- Path: `workspace/jobs/<job>/_prometheus/dashboards/<slug>.md` (charts) or `<slug>.js` (tables / libs) — **flat**. Nested paths are **not** plugins.
- Slug = basename without `.md` / `.js` (`health.md` → `health`). No `..`, no `/` in slug. A `.md` and `.js` with the same slug **fail the build**.
- Relative imports (`./metrics.js`) resolve to sibling `/api/buckets/{id}/dashboards/{job}/{slug}` URLs (same-origin; CSP `script-src 'self'`).
- Do not load chart libraries from a CDN. Plot is vendored; authors use `Plot` from the page stdlib.

### Plugin contract

Every hub or detail **JS** plugin:

```js
export const meta = { title: "Health", kind: "list" }; // kind: list | detail | lib
export default async function render(ctx) { /* ... */ }
```

Markdown pages use YAML front matter instead (`title`, `kind`, `timeBar`, `list` / `listLabel` for detail). `kind: "lib"` modules export helpers only — no `render` required; they are not listed on the hub. For JS, meta `title` / `kind` are parsed with a regex from source (`title: "..."` / `kind: "..."`); keep them as **quoted string literals** so the hub list works.

| kind | Hub | Route `instance` | Role |
|------|-----|------------------|------|
| `list` or omitted | shown | optional | Primary entry |
| `detail` | hidden | required (fail with back link if missing) | Drill-down |
| `lib` | hidden | n/a | Shared PromQL / colors |

### Authoring steps

1. **Create the file** — `workspace/jobs/api/_prometheus/dashboards/overview.md` (charts) or `overview.js` (tables).
2. **Charts:** YAML front matter + a data cell + Markdown with `${…}` and `Plot` / `linePlot`. The host calls `requirePrometheus`, draws the time bar, and re-runs the page on range/live. See [Dashboard build](#dashboard-build).
3. **Tables:** `ctx.requirePrometheus` first, then `ctx.page` + `kit.metricTableHtml` / `bindMetricTable` ([List + detail](#list--detail)).
4. **Query only through `prom` / `ctx.prom`** — never `fetch` Prometheus `/api/v1/query*` from the browser; never load chart libraries from a CDN (`kit.loadPlot` is bundled).
5. **Label matchers** — `kiveJobSelector(job)` / `kit.kiveJobSelector(ctx.job)`. Do **not** hardcode a job string.
6. **`kive build`** then open Observe → Dashboards. Redeploy of the **app** job is not required for plugin source (catalog-only). Scrape still needs a prometheus redeploy when targets change. On a server bucket, push the catalog (`kive push`).

### List + detail

List plugin (`kind: "list"`): `prom.fetchInstant`, map rows with `href: hrefTo("node_detail", instance)`, then `ctx.page` + `metricTableHtml` + `bindMetricTable` + `ctx.live`. Pattern from `tests/fixtures/dashboard_plugins/kive_node_agent/nodes.js` (use `ctx.job` instead of a job constant):

```js
export const meta = { title: "Nodes", kind: "list" };

export default async function render(ctx) {
  const { job, root, prom, kit, navigate, href, hrefTo } = ctx;
  const { metricTableHtml, bindMetricTable, statsRowHtml } = kit;

  if (!(await ctx.requirePrometheus({ retry: () => render(ctx) }))) return;

  const nodeInfo = await prom.fetchInstant(`up{${kit.kiveJobSelector(job)}}`);
  const detailHref = (instance) => hrefTo("node_detail", instance);
  const hosts = (nodeInfo || []).map((row) => {
    const instance = row.metric?.instance || "";
    return {
      instance,
      hostname: row.metric?.hostname || instance,
      ip: (instance.split(":")[0] || instance).trim(),
      href: detailHref(instance),
    };
  });

  ctx.page({
    title: "Nodes",
    crumbs: [{ label: "Dashboards", href: href.monitoring }, { label: "Nodes" }],
    body: metricTableHtml({
      columns: [{ key: "name", label: "Name", sortable: true }],
      rows: hosts,
      emptyLabel: "No targets found",
    }),
  });

  bindMetricTable(root, { onNavigate: navigate });
  ctx.live(async () => {
    /* refresh row metrics via table.updateRows + prom.byInstance */
  });
}
```

Detail **charts** are Markdown with `kind: detail` and `list: overview` (the hub slug to go back to). Table detail plugins stay JS and still `ctx.fail` when `instance` is missing.

```markdown
---
title: Node detail
kind: detail
list: overview
listLabel: Overview
---
```

List plugins link here with `hrefTo("node_detail", instance)` (or `drill` / `linkList` on Markdown pages).

### Routing

| URL | What |
|-----|------|
| `#/buckets/<id>/observe/dashboards` | Hub (groups by job; hides `detail` / `lib`; client-side filter by job, title, slug) |
| `#/buckets/<id>/observe/dashboards/<job>/<slug>` | List plugin |
| `#/buckets/<id>/observe/dashboards/<job>/<slug>/<instance>` | Detail (`ctx.instance`) |

**Platform APIs**

| Piece | Role |
|-------|------|
| `GET /api/buckets/{id}/dashboards` | List plugins (`job`, `slug`, `title`, `kind`) |
| `GET /api/buckets/{id}/dashboards/{job}/{slug}` | Plugin module (`text/javascript`; Markdown is compiled) |
| `GET /api/buckets/{id}/observe/prometheus` | Status ping (`configured`, `ok`, `source`) |
| `GET /api/buckets/{id}/observe/prometheus/query` | Instant PromQL proxy |
| `GET /api/buckets/{id}/observe/prometheus/query_range` | Range PromQL proxy |
| `POST /api/buckets/{id}/observe/prometheus/batch` | Batched instant/range proxy (≤8 queries per POST; ≤2 in-flight PromQL per bucket across all clients) |
| `server/ui/pages/observe-dashboard.js` | Host: import plugin → `render(ctx)` |
| `server/ui/observe-plugin-host.js` | Host helpers on `ctx` |
| `server/ui/prom.js` + `observe-*.js` | Dashboard plugin (`kit` in page JS): client, live loop, stats, table, time bar, Markdown/Plot runtime |

URL resolution matches live alerts: `observe.conf` `prometheus.url` when set (empty disables fallback); otherwise the allocated Prometheus job. The proxy does not forward browser `Cookie` / `Authorization` headers upstream.

`ctx.prom` coalesces every `fetchInstant` / `fetchRange` / `fetchRangeLabeled` fired in one synchronous turn, then `POST`s `.../observe/prometheus/batch` in sequential chunks of 8 (the per-request cap). Kive allows at most 2 in-flight PromQL calls **per bucket** to Prometheus (shared across batches, single queries, alerts, and concurrent tabs). Extra queries wait for a slot until the request deadline, then time out — they do not pile onto Prometheus. Per-query timeouts/errors come back as an `error` on that item (HTTP 200); plugins see the same return shapes and empty-on-abort behavior as before. The `configured` probe still uses `GET .../query`.

### Verify (dashboards)

```bash
kive build
kive cat prometheus
kive cat prometheus get api overview.md
```

Open the hub; click the list plugin; confirm charts/stats; open a detail link. With Prometheus URL cleared (empty `observe.conf` `prometheus.url` and no allocation fallback), confirm the “Prometheus not configured” empty state and Settings.

### Pitfalls

- Nested `.md` / `.js` never appears on the hub.
- `kind: "lib"` / `"detail"` missing from the hub is expected.
- Markdown `title` comes from front matter; JS `meta.title` must be a quoted string literal or the hub falls back to the slug.
- Same slug as both `.md` and `.js` fails `kive build`.
- `prom.instant` / `fetchInstant` returning empty can mean error **or** no series — treat empty charts as no data (timeouts show a banner).
- JS plugins must `export default`; otherwise “Invalid dashboard plugin”.
- Changing plugins needs **`kive build`** (and the server using that catalog / `kive push`); not a worker rsync.
- `features.observe` omitted or `false` (the default) → 404 from dashboard and health APIs, no Dashboards/Logs/Alerts/Health. Enable with `features { observe(true); }`.

**Reference plugins:** List tables: `tests/fixtures/dashboard_plugins/kive_node_agent/` (`nodes.js`, `metrics.js`). Chart pages: [Dashboard build](#dashboard-build), `tests/zookeeper/_prometheus/dashboards/*.md`, and `node_detail.md` in the kive_node_agent fixture.

**Testing:** mock `/dashboards` + PromQL proxy in `tests/a11y` (`mockDashboardPlugins`, `mockObservePrometheusQuery`); cover empty / 502 / unconfigured states.

---

## Dashboard build

Chart pages are **Markdown** next to the job. Write prose, `${metrics}`, cards, and Plot marks. `kive build` compiles the page; Observe hosts crumbs, the time bar, live reload, and PromQL.

```mermaid
flowchart LR
  md["dashboards/slug.md"] --> build["kive build"]
  build --> host["observe-dashboard host"]
  host --> page["cards grid Plot"]
  host --> prom["prom.series / prom.instant"]
```

### Design

1. **Host owns the shell.** Crumbs, `requirePrometheus`, time bar, live preset windows, timeout banner. The page body is Markdown + Plot — not a wall of chart-boxes.
2. **Data is tidy.** `prom.series(expr, { label, topN })` returns `[{ date, value, series }]`. `prom.instant(expr)` returns a number when the vector is a single sample.
3. **Two styles.** Tables: `ctx.page` + `metricTableHtml`. Graphs: `_prometheus/dashboards/<slug>.md`.
4. **Labels.** Match `kive_job` with `kiveJobSelector(job)`.

### Walkthrough

YAML front matter sets the hub title and time bar. A fenced `js` cell loads data (not shown as code in Observe). Markdown below is the page.

````markdown
---
title: Overview
kind: list
timeBar: 15m
---

```js
import { upExpr, byHost } from "./metrics.js";
const sel = kiveJobSelector(job);
const upCount = await prom.instant(`count(${upExpr(job)} == 1)`);
const up = await prom.series(byHost(upExpr(job)), { label: "host", topN: 8 });
```

Nodes up: ${upCount}

## Availability

${twoCol(
  card("up", resize((width) => linePlot(up, { width, label: "up" })))
)}
````

Each step below is a **delta** on the same page.

1. **Front matter + heading** — `title` is the Observe h2; a matching Markdown `# title` is stripped so it is not duplicated. `##` sections become h3.
2. **One chart** — `prom.series` then `linePlot` (or `Plot.plot` with `Plot.lineY` / `Plot.areaY`, `tip: true`, and `Plot.crosshairX`) inside `resize((width) => …)` so the figure follows the card. `linePlot` / `areaPlot` add a hover tooltip, a click-to-pin crosshair, and a color legend when there is more than one series. Click a swatch to hide that series (click again to show it); hidden series stay in the legend and survive live/range refresh. `percent: true` pins the y-axis to 0–100 (PromQL values are already percentages). Other charts include 0 and nice ticks. Series colors use Observe `--chart-1`…`--chart-8` unless `color.range` is set.
3. **Time bar** — default `15m`. Changing 15m/1h/3h re-runs the page; the current body stays visible until the next fetch swaps in. Live preset windows keep sliding with `linePlot` / `areaPlot` pinned to `time.end` on the right; custom range stays pinned. Drag horizontally across a chart to zoom the dashboard window to that subset (every card refetches); **Reset zoom** returns to the preset or custom range, and live ticks stay paused while zoomed. Hover is per-chart (tooltip + crosshair); click pins until you click again (live ticks skip while a tip is pinned). Legends are Plot swatches, not a synced D3 crosshair across cards. Axis and tip times follow the UTC/local preference (the time bar zone button; the same choice as Logs and Health).
4. **Inline metrics** — `${upCount}` in prose (and `stat("Nodes up", upCount)` strips) update on live tick.
5. **Grid** — `twoCol(card(…), card(…))` or `columns(1–4, …)` (one column under ~900px). Cards use Observe tokens (no notebook-white Plot canvas). Raw `grid grid-cols-2` HTML still works.
6. **Shared `kind: "lib"`** — keep PromQL in `metrics.js` and `import` it. Relative `./metrics.js` resolves to the sibling dashboard API URL.
7. **Detail** — `kind: detail` plus `list: ensemble` (back crumb). Missing `instance` fails with a back link. Title is the instance (mono).
8. **Drill-down** — `link("ensemble", "Ensemble")` opens another list page. `drill("node_detail", instance, host)` and `linkList("node_detail", instances(upRows))` open a detail page. Table plugins use `hrefTo("node_detail", instance)`.

Empty series keep the Plot frame and overlay “No series in this range” inside the card. Prometheus timeouts keep the page chrome and show a banner + Retry (empty charts say “Timed out”).

### Stdlib (in scope of the page)

`Plot`, `display`, `resize`, `html`, `card`, `twoCol`, `columns`, `stat`, `hrefTo`, `link`, `drill`, `linkList`, `instances`, `job`, `instance`, `prom`, `kiveJobSelector`, `time`, `emptyChart`, `linePlot`, `areaPlot`, formatters (`formatCount`, `formatPercent`, `formatLatencyMs`, `formatGB`, `formatNetSpeed`, `formatIops`, `formatDiskThroughput`), `href`.

`prom.series(expr, { label, topN, includeZero })` → tidy rows. `prom.instant(expr)` → number or labeled rows. `prom.fetchInstant` remains for raw vectors (metric labels).

Not in v1: `npm:` imports, FileAttachment, data loaders, `viewof` / Observable Inputs, DuckDB, `observable preview`.

Reference: `tests/zookeeper/_prometheus/dashboards/health.md` — keep `job` from the host, not a hardcoded job constant.

---

## Build (`kive build`)

Runs only when a **prometheus server job** exists in the workspace.

### Validation (all jobs)

- Scrape YAML shape, port references, forbidden SD configs
- Alert YAML shape, global unique alert names, runbook file references
- Mutual exclusion: `scrape.yaml` / `scrape.yml` vs `scrape.yaml.tpl` / `scrape.yml.tpl` (exactly one); `prometheus.yml` vs `prometheus.yml.tpl`
- Markdown dashboards: each `_prometheus/dashboards/<slug>.md` must compile; a `.md` and `.js` with the same slug fail the build

All `_prometheus/` files are stored in **`job_files`**. Alerts, runbooks, and dashboards are **not** written to KV.

### Scrape KV (`kive/prometheus/*`)

| KV key | Content |
|--------|---------|
| `scrape_configs` | JSON array of unexpanded configs for jobs in **`scrape_jobs`** |
| `scrape/<job>` | Per-job unexpanded scrape configs (always written when scrape file exists) |
| `scrape_jobs` | Comma-separated jobs included in the aggregate catalog |
| `scrape_jobs_length` | Count of `scrape_jobs` |

**Aggregate inclusion:** a job with `kive:port/*` targets is listed in `scrape_jobs` / `scrape_configs` only when it has at least one **active** allocation. Jobs with only literal targets are always included.

At deploy, jobs with zero expanded targets are **skipped** (not an error).

Inspect after build:

```bash
kive cat prometheus
kive cat prometheus get api scrape.yaml
kive cat prometheus scrape
kive cat kv get kive/prometheus scrape_jobs
kive cat kv get kive/prometheus scrape/<job>
```

---

## Deploy assembly

When staging the prometheus job (see [deploy.md](/reference/cli/deploy#prometheus-job-staging)):

1. **Alert rules** — copy each `_prometheus/alerts/*.yaml` from `job_files` to `rules/<kive_job>/` for jobs with ≥1 **non-removed** allocation (active or disabled); add **`rules/kive/certs.yaml`** when server config exists (`annotations.runbook` is preserved as authored)
2. **Config** — render `prometheus.yml.tpl` with **`{{ scrapeConfigs }}`** and **`{{ ruleFiles }}`**
3. **Cert metrics** — after deploy commit, best-effort remote write of cert expiry gauges (not at build)

Runbooks and Observe dashboard plugins are **not** assembled onto the Prometheus worker.

Mount on the prometheus container:

```yaml
volumes:
  - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
  - ./rules:/etc/prometheus/rules:ro
```

### Option B — static `prometheus.yml`

If **`prometheus.yml`** exists and **`prometheus.yml.tpl` does not**, the file is copied as-is with no kive injection. Use for fully manual setups.

**Do not define both** — build fails with `ErrInvalidJob`.

### Alert rules at deploy

Deploy **assembles** alert YAML from each eligible job's `_prometheus/alerts/` in `job_files` into `rules/<kive_job>/` under the prometheus staging tree.

---

## Operator workflow

```bash
kive build
kive deploy --jobs api,...
kive deploy --jobs kive_prometheus
```

Prometheus should run with **`--web.enable-lifecycle`** so config reload works after deploy.

### Certificate alerts

When the **prometheus** job ships server config, deploy assembles **`rules/kive/certs.yaml`** alongside per-job alert files. These rules fire on pushed cert metrics (`kive_cert_expiring`, `kive_cert_expired`, etc.) — see [certs.md](/reference/certs#prometheus-metrics-optional).

After **`kive deploy`**, kive pushes current cert expiry gauges via Prometheus remote write to:

```text
https://<prometheus-allocation>:<prometheus_port_http>/api/v1/write
```

Push runs **only at deploy** (not **`kive build`**). Discovery uses the first non-removed allocation of the **prometheus** job from the workspace. If that job has no server config or no allocations, push is skipped.

Kive verifies the Prometheus TLS certificate with the host system roots plus the local bucket's **`secrets/ca-trust.crt`**. The bundle must contain the CA that signed the Prometheus certificate, and the certificate must include the allocation IP in its IP SANs.

Requires **`--web.enable-remote-write-receiver`** on Prometheus (in addition to lifecycle):

```yaml
command:
  - '--web.enable-lifecycle'
  - '--web.enable-remote-write-receiver'
```

When **`secrets/job/kive_prometheus`** defines **`admin_username`** and **`admin_password`**, cert metric remote write uses HTTP Basic auth (same credentials as the Prometheus UI). If the web UI is protected, both secrets must be set or deploy logs a cert-metrics push error.

---

## Verify (packs)

```bash
kive build
kive cat prometheus
kive cat prometheus get <job> scrape.yaml
kive cat prometheus get <job> alerts/alerts.yaml
kive cat prometheus scrape
kive cat kv get kive/prometheus scrape_jobs
kive deploy --jobs <job>
kive deploy --jobs kive_prometheus
```

UI: Prometheus targets **up**; Observe → Dashboards; Alerts → Runbooks.

Example install (same as [reference stacks](/guides/reference-stacks#prometheus)):

```bash
cp -R examples/prometheus/node_exporter workspace/jobs/node_exporter
cp -R examples/prometheus/kive_prometheus workspace/jobs/kive_prometheus
kive build
kive deploy --jobs node_exporter,kive_prometheus
kive health_check --jobs node_exporter,kive_prometheus --wait --verbose
```

---

## Participation

| Job has | Scraped | Rules loaded | Runbooks | Dashboards |
|---------|---------|--------------|----------|------------|
| `_prometheus/scrape.yaml` only | yes | no | no | no |
| `_prometheus/alerts/` only | no | yes | no | no |
| `_prometheus/dashboards/` only | no | no | no | yes |
| both scrape + alerts | yes | yes | optional | optional |
| neither | no | no | no | no |

---

## Worked references

| Example | What it shows |
|---------|----------------|
| `examples/prometheus/node_exporter/_prometheus/` | Minimal pack: plain scrape + one alert, no dashboards |
| `examples/prometheus/kive_prometheus/` | Server job: `prometheus.yml.tpl` + Compose |
| `tests/zookeeper/_prometheus/scrape.yaml.tpl` | Build-time `.tpl` + RE2 relabel |
| `tests/zookeeper/_prometheus/alerts/alerts.yaml.bt` | Clone-only `[[job_name]]` alerts |
| `tests/zookeeper/_prometheus/dashboards/` | Chart pages — [Dashboard build](#dashboard-build) (`health.md`, `metrics.js`, `ensemble.js`) |
| `tests/fixtures/dashboard_plugins/kive_node_agent/` | List table (`nodes.js`) + Markdown detail (`node_detail.md`) |

---

## Related commands

| Command | Role |
|---------|------|
| `kive build` | Validate `_prometheus/`; store in `job_files`; write scrape KV (when prometheus server job exists) |
| `kive deploy --jobs kive_prometheus` | Assemble rules and dashboards; render config; cert metric push |
| `kive cat kv get kive/prometheus scrape_jobs` | Inspect scrape catalog |
| `kive cat prometheus` | List jobs with `_prometheus/` content (from `job_files` / workspace) |
| `kive cat prometheus get <job> <path>` | Print one `_prometheus/` file |
| `kive cat prometheus scrape [--jobs …]` | Preview expanded scrape configs (same logic as deploy) |
