---
title: Kits
---
<!--
Copyright 2025 Kiruba Sankar Swaminathan. All rights reserved.
This documentation is not open source. It is published at https://kive.sh.
Documentation source is not covered by the public-domain dedication.
-->

A **kit** is a job you deploy. Download it from the [kit catalog](/kits/), unpack it so `job.conf.bt` is at the root of a directory under `workspace/jobs/`, then size it in the bucket and deploy over SSH.

Postgres HA, Kafka, OpenSearch, and the other jobs are separate zips. A kit with more than one role is more than one download. See [What a job zip contains](/blog/job-zip/).

**Prerequisites:** [Introduction](/start/01-introduction/) and a [prepared worker](/guides/prepare-worker/).

## Flow

```text
download zip → workspace/jobs/<name>/ → bucket.jobs.conf → kive build → kive deploy
```

1. Download the job from [Kits](/kits/).
2. List workers in `workspace/workers.conf` with labels that match the job selectors.
3. Size the job in `workspace/bucket.jobs.conf`.
4. Run `kive build`, then `kive deploy`.

Rolling upgrades: [rolling deploy](/guides/rolling-deploy/).
Manifest fields: [manifest](/reference/manifest/).

## Kit and kive versions

A kit can declare the oldest kive binary that understands it:

```text
version("16.0.6")
min_kive_version("0.12.1")
```

`version` is the kit's own release. `min_kive_version` is the kive release. `kive build`, `kive deploy`, and importing the zip into `kive edit` compare it with `kive version`.

When the binary is older, kive stops before it tries the rest of the manifest:

```text
kit requires kive >= v0.12.1 (this binary is v0.9.5)
hint: upgrade the kive binary, or use an older kit version from the catalog
```

Upgrade kive, or download an older kit zip from the catalog. The kit page lists the kive release each zip needs. A local `dev` build does not enforce the check.

A binary from before this field existed reports `unknown setting "min_kive_version"` instead. That also means the binary is too old for the kit. From this release on, an unknown manifest setting that is not a typo adds: `this kit may target a newer kive (running vX); check the kit's required kive version`.
