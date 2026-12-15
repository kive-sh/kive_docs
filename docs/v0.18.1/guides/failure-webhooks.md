---
title: "Run webhooks (server only)"
description: Server-wide and per-bucket HTTP notifications for watched kive run events, with per-webhook timeout, retry, and event subscription.
---
<!--
Copyright 2025 Kiruba Sankar Swaminathan. All rights reserved.
This documentation is not open source. It is published at https://kive.sh.
Documentation source is not covered by the public-domain dedication.
-->


**Run webhooks** are a **`kive server` only** feature. When a watched run fires a subscribed lifecycle event, the server POSTs a small JSON payload to one or more HTTP(S) URLs. There is no CLI-host webhook for local `kive build` / `kive deploy`.

**Prerequisites:** a running [kive server](/reference/cli/server/). Per-bucket overrides also need [push](/guides/cli-and-server-workflows/).

### Example `webhook.conf`

Put this at the **bucket root** (next to `kive.conf`), then `kive build` and `kive push`:

```text
# webhook.conf — multiple destinations
webhook {
  url("https://hooks.example/pagerduty");
  timeout("10s");
  retry(3);
  # events defaults to "run.failed"
};
webhook {
  url("https://hooks.example/slack");
  events("run.started", "run.succeeded", "run.failed");
};
```

To mute a bucket that would otherwise use the server-wide default:

```text
# webhook.conf
webhook {
  url("");
};
```

**Default events (breaking):** omitting `events(...)` subscribes to **`run.failed` only**. To restore all three lifecycle events, set `events("run.started", "run.succeeded", "run.failed")`.

---

## What fires

| Op (`op` field) | Eligible |
|-----------------|----------|
| `build` | yes |
| `deploy` | yes |
| `health_check` | yes |
| `push` | yes |
| `source_rollback` | yes |
| `promote` | yes |
| Other ops (`gc`, job start/stop, hooks, probes, …) | **no** |

| Event | When |
|-------|------|
| `run.started` | Run enters `running` |
| `run.succeeded` | Run finishes successfully |
| `run.failed` | Run finishes failed |

Each webhook entry only receives events listed in its `events(...)` (default: `run.failed`). **Cancelled** runs do not notify. Delivery is **async** (does not block the run start/finish path); failures to reach the hook are logged on the server process.

### Alert events

When **`features.observe`** is enabled and the bucket has **both** a Prometheus URL and a ClickHouse DSN (for alert history), the server sampler records alert transitions every 15s. After each successful insert into `kive.alert_history`, matching webhook entries receive:

| Event | When |
|-------|------|
| `alert.firing` | An alert transitions to **firing** (including the first observation of an already-firing alert after server start is **not** re-notified — state is seeded from history) |
| `alert.resolved` | A previously **firing** alert disappears from Prometheus (resolved). Pending alerts that clear without firing send **no** webhook |

Example destination for Prometheus alerts (including error-log rules on `kive_log_errors_total`):

```text
webhook {
  url("https://hooks.example/alerts");
  events("alert.firing", "alert.resolved");
};
```

If ClickHouse or Prometheus is unset, alert webhooks are not emitted (run webhooks are unaffected).

---

## HTTP payload

The receiver gets JSON over HTTP (this is not `webhook.conf`):

`POST` with `Content-Type: application/json`:

```json
{
  "event": "run.failed",
  "bucket_id": "k7m2p9",
  "op": "deploy",
  "run_id": "…",
  "error": "short failure message"
}
```

| Field | Meaning |
|-------|---------|
| `event` | `run.started`, `run.succeeded`, or `run.failed` |
| `bucket_id` | Server bucket id (6-char `[0-9a-z]`) |
| `op` | Run operation name (table above) |
| `run_id` | Activity / run id (UUID; inspect logs in UI or `GET …/runs/{id}`) |
| `error` | Present on `run.failed` only; truncated to **2 KiB** |

### Alert payload

`POST` with `Content-Type: application/json`:

```json
{
  "event": "alert.firing",
  "bucket_id": "k7m2p9",
  "name": "api error log spike",
  "fingerprint": "…",
  "severity": "warning",
  "labels": { "alertname": "api error log spike", "kive_job": "api" },
  "annotations": { "summary": "…", "runbook": "error_log_spike" },
  "value": "0.12",
  "active_at": "2026-08-01T12:00:00.000000000Z",
  "observed_at": "2026-08-01T12:05:15.123000000Z"
}
```

| Field | Meaning |
|-------|---------|
| `event` | `alert.firing` or `alert.resolved` |
| `bucket_id` | Server bucket id |
| `name` | Alert name (`alertname` label when present) |
| `fingerprint` | Stable hash of label set (same as History) |
| `severity` | From `severity` label when present |
| `labels` / `annotations` | Prometheus rule labels and annotations |
| `value` | Prometheus alert value string when present |
| `active_at` / `observed_at` | UTC RFC3339Nano timestamps |

When ClickHouse history is recorded, the sampler may **append** Observe deep links to `annotations.description` (not `summary`): a hash URL to **Logs** for the resolved job (`source_job`, else `kive_job`, else `job`) with the errors preset, and either a link to that job’s **`health`** dashboard or the text `health dashboard is missing`. The same enriched `annotations` are sent on alert webhooks. Live Prometheus polling is unchanged.

Receiver expectations: respond **2xx** within the entry's timeout (default **5s**). On non-2xx or timeout, the server retries up to `retry` extra times with a fixed **1s** delay between attempts.

---

## Resolution order

Per watched notify:

1. **Bucket `webhook.conf` present** → use its entries. Lone empty `url("")` → **disable** for that bucket (server default ignored). Matching entries (by `events`) are POSTed **in parallel**.
2. **No bucket file** → server-wide default entries (`KIVE_SERVE_WEBHOOK_URL` or `webhook_file`).
3. **Nothing configured** → no-op.

```mermaid
flowchart TD
  evt[Watched op event fires] --> bucket{"webhook.conf present?"}
  bucket -->|"yes, one or more entries"| filter["Filter by entry events"]
  filter --> postBucket["POST each matching entry"]
  bucket -->|"yes, lone empty url"| skip[No notify]
  bucket -->|no| server{"Server defaults set?"}
  server -->|yes| filterS["Filter server entries by event"]
  filterS --> postServer["POST each matching entry"]
  server -->|no| skip
```

---

## Server-wide default

Set once for `kive server` (all buckets without an override):

```bash
# Direct URL (not stored in kive.server.conf) — single entry, default timeout/retry/events
KIVE_SERVE_WEBHOOK_URL=https://hooks.example/kive \
  kive server --root /var/kive --token "$KIVE_SERVE_TOKEN"

# Or path to a 0600 block-conf file (same format as webhook.conf)
# kive.server.conf: webhook_file("/etc/kive/run-webhook.conf");
# or: --webhook-file /etc/kive/run-webhook.conf
```

Example `webhook_file` contents:

```text
webhook {
  url("https://hooks.example/kive");
  retry(2);
};
```

**Migration:** a bare-URL file (plain `https://…` with no `webhook { }` wrapper) no longer parses. Wrap the URL as shown above.

| Source | Notes |
|--------|-------|
| `KIVE_SERVE_WEBHOOK_URL` | Wins over `webhook_file` when both are set; one entry with defaults |
| `--webhook-file` / `KIVE_SERVE_WEBHOOK_FILE` / `webhook_file` | Block conf; each URL must be `http` or `https` with a host |

Invalid URL or out-of-range timeout/retry at server start → server fails to start. Flags/env precedence: [configuration — kive.server.conf](/reference/configuration/#kive-server-conf).

---

## Per-bucket override (`webhook.conf`)

| Setting | Required | Default | Notes |
|---------|----------|---------|-------|
| `url("…")` | yes | — | Empty only as the sole block (disable) |
| `timeout("5s")` | no | `5s` | Go duration; max `60s` |
| `retry(n)` | no | `0` | Extra attempts after the first; max `10` |
| `events("…", …)` | no | `run.failed` | One or more of `run.started`, `run.succeeded`, `run.failed`, `alert.firing`, `alert.resolved` |

Up to **8** `webhook { }` blocks. Duplicate URLs are rejected.

Author block conf in the local Git root as `webhook.conf`, then:

```bash
kive build
KIVE_SERVE_TOKEN=... kive push
```

| Push behavior | Result |
|---------------|--------|
| `webhook.conf` present | Install / replace live override |
| File omitted | Leave server copy unchanged |
| Missing on server | Fall back to server default |

**Push-only:** Settings UI and `GET /api/buckets/{id}/webhook` are **read-only**. Author `webhook.conf` in the local Git bucket root, then `kive build` and `kive push` (see above).

---

## UI and API

| Surface | Role |
|---------|------|
| Settings → Run webhook | Status badge + entry list (or “(server default)” / “(none)” / “(disabled)”) |
| `GET /api/buckets/{id}/webhook` | `{ configured, url, entries, server_default }` |

- `configured` — bucket file present (even when entries empty = explicit disable)
- `url` — first bucket override URL (empty when disabled or missing; prefer `entries`)
- `entries` — `[{url, timeout_ms, retry, events}]`
- `server_default` — whether the process has server-wide entries (URLs are never returned)

---

## Setup checklist

1. Stand up a receiver that accepts JSON POSTs and returns 2xx quickly.
2. Set a server-wide default (`KIVE_SERVE_WEBHOOK_URL` or block-conf `webhook_file`) for most buckets.
3. For a noisy or special bucket: add root `webhook.conf` with dedicated entries (or `url("");` to mute), then `kive build` → `kive push`.
4. Trigger a watched op and confirm subscribed event payloads on the receiver; check server process logs if nothing arrives.
5. Open the bucket **Settings** page to confirm status matches intent.

---

## Limits

| Limit | Detail |
|-------|--------|
| Server-only | No local CLI-host run webhook |
| Watched ops only | Not every async op (see table) |
| Best-effort | Async; per-entry timeout (default 5s); optional retry with 1s delay |
| URL scheme | `http` / `https` only; max **8 KiB** URL length |
| Entries | At most **8** per conf file |
| Config format | One or more `webhook { … }` blocks |

---

## Related

- [server](/reference/cli/server/) — flags, ownership
- [configuration — webhook.conf](/reference/configuration/#webhookconf) · [kive.server.conf](/reference/configuration/#kive-server-conf) (`webhook_file`)
- [push](/reference/cli/push/) — installs `webhook.conf`
- [CLI and server workflows](/guides/cli-and-server-workflows/)
- [bucket-promotion](/guides/bucket-promotion/) — `promote` uses the same webhook path
