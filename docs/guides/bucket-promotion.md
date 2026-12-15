---
title: "Bucket promotion (server only)"
description: Promote workspace revisions between server buckets — soak, schedule, force promote, and markers.
---
<!--
Copyright 2025 Kiruba Sankar Swaminathan. All rights reserved.
This documentation is not open source. It is published at https://kive.sh.
Documentation source is not covered by the public-domain dedication.
-->


**Bucket-layer promotion** is a **`kive server` only** feature. It copies a soaked upstream **`workspace/`** revision into a downstream server bucket, then **build + deploy** on that target. There is no CLI `kive promote` on a laptop bucket.

Do **not** confuse this with deploy’s per-allocation hash “promote” (`applied_hash` after a successful rollout). That exists on every CLI host; this guide is only about **environment layers** (for example test → uat → prod) under one `kive server`.

**Prerequisites:** [CLI and server workflows](/guides/cli-and-server-workflows/) (push + server build/deploy). Two or more server buckets under the same `kive server --root`. Enable the product surface with `features { promotion(true); }` in the target’s **`kive.conf`** (see below).

---

## What it does

```mermaid
flowchart LR
  push["kive push to source"] --> deploySrc[Source deploy succeeded + changed]
  deploySrc --> soak[Soak + optional schedule]
  soak --> copy["Copy workspace from source_revision artifact"]
  copy --> bd["Target build + deploy"]
  bd --> retain["Retain revision on target"]
```

| Piece | Behavior |
|-------|----------|
| Feature flag | `features { promotion(true); }` in **`kive.conf`** — required for the Promotion UI, promotion APIs, and auto-promote scheduler |
| Config | Root `promotion.conf` in the **downstream** Git bucket; installed only by **`kive push`** |
| Candidate | Upstream **deploy history** entry: `succeeded`, `changed=true`, retained `source_revision` |
| Copy | **`workspace/`** from that immutable revision — **not** the source’s live tree; skips installing source `workers.conf` / `disabled.conf` |
| Kept on target | `kive.conf`, `templates/`, secrets, catalog / KV, SSH; under `workspace/`: `workers.conf` and `disabled.conf` (never taken from the source revision) |
| After success | Target build + deploy; revision retained (including optional overall-version `--label` from push); `current` and `last_successful` set so chains work |
| Scheduler | About once a minute; also after push/rollback that installs `promotion.conf` |

---

## Configure `promotion.conf`

Enable the feature in the target’s **`kive.conf`**, then author block conf in the local Git root as `promotion.conf`, then `kive push`.

```text
# kive.conf
features {
  promotion(true);
};
```

Without `features.promotion`, the Promotion nav is hidden and promotion/marker APIs return **404**.

```text
promotion {
  enabled(true);
  source_bucket_id("k7m2p9");
  soak(24);
  soak_unit("hours");
  selection("latest");
  schedule {
    timezone("America/New_York");
    window {
      recurrence("weekly");
      days("sat", "sun");
      start("00:00");
      end("23:59");
    };
  };
};
```

| Field | Meaning |
|-------|---------|
| `enabled` | Scheduler considers this bucket when `true`. Force promote still works when `false` (if `source_bucket_id` is set), unless a **freeze** schedule is active. |
| `source_bucket_id` | Upstream bucket id (6-char `[0-9a-z]`; required when enabled). No self-links; cycles are rejected. |
| `soak` / `soak_unit` | Bake time after the source deploy ends (`minutes`, `hours`, or `days`). |
| `selection` | `latest` (newest eligible) or `fifo` (oldest not yet applied after the first fresh tip pull). |
| `step_delay` / `step_delay_unit` | Optional. FIFO only: cooldown after each local promote finishes (`EndedAt`) before the next auto-promote may start (`minutes`, `hours`, or `days`; omit or `0` = no gap). Ignored for `latest`. |
| `schedule` | Optional. If set: `window` blocks (OR) and optional IANA `timezone` (omit to inherit from **`kive.conf`**, default **`UTC`**). |

**Schedule and freeze** (optional):

Gates layer in order: **soak** → **allow `schedule`** → **`freeze` block**. You can use both together.

| Order | Gate | Conf | Force |
|-------|------|------|-------|
| 1 | Soak (+ optional FIFO `step_delay`, pull gate) | `soak` / … | Skips soak / step_delay / pull gate |
| 2 | Allow windows | `schedule { … }` | Skips allow windows |
| 3 | Freeze | `freeze { … }` | **Blocked** while freeze active |

**Allow** (weekend promote window after soak):

```text
promotion {
  enabled(true);
  source_bucket_id("k7m2p9");
  soak(24);
  soak_unit("hours");
  selection("latest");
  schedule {
    timezone("America/New_York");
    window {
      recurrence("weekly");
      days("sat", "sun");
      start("00:00");
      end("23:59");
    };
  };
};
```

**Layered allow + freeze** (promote only on weekends, but freeze Saturdays):

```text
promotion {
  enabled(true);
  source_bucket_id("k7m2p9");
  soak(24);
  soak_unit("hours");
  selection("latest");
  schedule {
    timezone("America/New_York");
    window {
      recurrence("weekly");
      days("sat", "sun");
      start("00:00");
      end("23:59");
    };
  };
  freeze {
    enabled(true);
    reason("Saturday change freeze");
    schedule {
      timezone("America/New_York");
      window {
        recurrence("weekly");
        days("sat");
        start("00:00");
        end("23:59");
      };
    };
  };
};
```

**Freeze always-on** (no windows):

```text
freeze {
  enabled(true);
  reason("incident freeze");
};
```

**`freeze` fields:** `enabled` (default true when the block is present), optional `reason`, optional nested `schedule { timezone; window… }` (omit windows = always frozen while enabled; omit `timezone` to inherit from **`kive.conf`**).

**Schedule window fields** (each `window`):

- `recurrence`: `daily` \| `weekly` (default if empty) \| `monthly` \| `yearly`
- `start` / `end`: local `HH:MM` (overnight when `end <= start`)
- `weekly`: `days` (`mon`…`sun`)
- `monthly` / `yearly`: `monthly_by` `day` (`monthdays` `1`–`31` and/or `"last"`) or `weekday` (`week`: `first`…`fourth`/`last` + `weekday`)
- `yearly` requires `months` (`1`–`12`); other recurrences may filter with `months`

Schema details: [server — Bucket layer promotion](/reference/cli/server/#bucket-layer-promotion) · conf example: [configuration](/reference/configuration/#promotionconf).

**Push-only:** `POST /api/buckets` create/update reject a `promotion` field. Omit `promotion.conf` from a later push to **leave** the server copy unchanged.

---

## Setup (two layers)

1. Create source and target server buckets (UI or API). Note both bucket ids (6-char `[0-9a-z]`).
2. **Source** Git bucket: normal `workspace/` / `kive.conf`. `kive build` → `kive push (push.conf server + bucket_id = source id)` with optional `--label` overall version (and deploy, e.g. `--server-deploy` or UI). Ensure a deploy that **changed** workers and **succeeded** so history has a retained `source_revision`. The label is retained with the revision and shown on deploy/promotion history across layers.
3. **Target** Git bucket: env-specific `kive.conf` / templates / secrets as usual. Enable `features { promotion(true); }` in **`kive.conf`**. Add `promotion.conf` (block conf) with `source_bucket_id(…)`, soak, selection, optional `schedule`, and `enabled(true)`.
4. `kive build` → `kive push (push.conf server + bucket_id = target id)`.
5. Open the target’s **Promotion** tab (or `GET /api/buckets/{id}/promotion`): check config, `next_eligible_at`, `pull_blocked_reason`.
6. Wait for soak (+ schedule), or **Force promote**.
7. Watch Activity for the `promote` run (workspace copy → build → deploy).

Longer chains (test → uat → prod): each downstream `source_bucket_id` points at the previous tier. A successful promote copies the revision artifact forward so the next layer can see it in deploy history.

---

## Eligibility and gates

A source deploy is eligible when all of these hold (force skips soak, **allow**-schedule windows, FIFO `step_delay`, and the pull gate — **not** an active **freeze** schedule):

1. History status **succeeded** and **`changed=true`**
2. Non-empty `source_revision` still retained on the source
3. Strictly after the target’s high-water cursor (unless force retry)
4. Soak elapsed
5. Allow-schedule window open (if allow `schedule` configured)
6. **FIFO `step_delay`:** if set, enough time since the newest local promote `EndedAt` (first promote has no cooldown)
7. **Pull gate:** target has no deploy history, **or** its **newest** deploy **succeeded**. Failed/cancelled newest deploy blocks auto pulls until a deploy succeeds (or force)
8. **Freeze:** if `freeze.enabled` and now is inside a freeze window (or freeze has no windows), auto and force are blocked (`pull_blocked_reason: promote_freeze`, promote API **`409`**)

After a promote that already replaced `workspace/` but then failed build/deploy, the cursor advances so the scheduler does not loop on the same revision; **force** can retry it (unless freeze is active).

---

## Force promote

UI **Force promote**, or:

```bash
# API (bearer token required)
curl -sS -X POST \
  -H "Authorization: Bearer $KIVE_SERVE_TOKEN" \
  "https://kive.example/api/buckets/<target-bucket-id>/promote?force=true"
```

Skips soak, **allow**-schedule windows, FIFO `step_delay`, last-deploy pull gate, and works when `enabled` is false. Does **not** skip an active freeze schedule. Still needs a resolvable candidate (or force retry of the applied revision). Same exclusivity as other ops: **`409`** if the bucket is busy or freeze is active, **`503`** if `max_concurrent_ops` is full.

---

## UI and API

| Surface | Role |
|---------|------|
| Promotion tab | Shown when `features { promotion(true); }` is set in **`kive.conf`**. Setup (read-only config + Force), History, Markers |
| `GET …/promotion` | `{ config, state, next_eligible_at?, pull_blocked_reason? }` (**404** if feature off) |
| `POST …/promote` | Start promote (`force` query/body); `202 { run_id }` (**404** if feature off) |
| `GET …/source/revisions/markers` | Markers on this bucket **as a source** (consumers that pulled) (**404** if feature off) |
| `GET` / `DELETE …/markers/{consumerId}` | Inspect or clear one consumer marker (**404** if feature off) |

Failed `promote` runs can fire the same [run webhook](/guides/failure-webhooks/) as build/deploy (`run.started` / `run.succeeded` / `run.failed`).

---

## Markers, history, GC

| Artifact | Location / role |
|----------|-----------------|
| Promote cursor + history | Target `.kive/promotion-state.json` — `last_source_revision` is the selection high-water mark |
| Consumer markers on source | `.kive/source-revisions/markers/<consumer-id>.json` — written **only after a successful** promote; GC pins / success audit (cap **50** entries per consumer) |
| Deploy history (candidate pool) | Rows for retained revisions are kept; GC drops history only for gone revisions |
| Peer GC pins | Downstream promotion/history pins keep upstream revisions from prune — [gc](/reference/cli/gc/) |

**Fresh pull:** both `latest` and `fifo` select the newest eligible (`succeeded` + `changed`) upstream deploy. After that, `fifo` walks forward one revision at a time via the target’s `last_source_revision`.

**Push gate:** if any consumer markers exist on a bucket and there are already **50** distinct promotable (`succeeded`+`changed`) revisions in deploy history, further pushes are rejected (**409**) until markers are cleared or promotions/GC reduce the set.

Markers are **not** the selection cursor. Deleting a marker on the source clears GC pins / audit for that consumer; it does **not** reset the consumer’s `last_source_revision`.

---

## Limits

| Limit | Detail |
|-------|--------|
| Server-only | No local-bucket scheduler or CLI promote |
| Homonym | Deploy hash promote ≠ bucket-layer promote |
| Concurrency | One run per bucket; promote shares `max_concurrent_ops` (default **2**) |
| No live-workspace fallback | Missing revision artifact → resolve fails |
| Config format | Root `promotion.conf` block conf (same on Git and server) |

---

## Related

- [server — Bucket layer promotion](/reference/cli/server/#bucket-layer-promotion)
- [CLI and server workflows](/guides/cli-and-server-workflows/)
- [push](/reference/cli/push/) — installs `promotion.conf`
- [gc](/reference/cli/gc/) — revision pins
- [configuration](/reference/configuration/) — `max_concurrent_ops`
