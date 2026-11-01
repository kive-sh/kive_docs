---
title: Kive
description: Agentless workload orchestrator for a fixed Linux SSH fleet.
template: splash
hero:
  title: Kive
  tagline: Agentless workload orchestrator for a fixed Linux SSH fleet.
  actions:
    - text: Start the tutorial
      link: start/
      icon: right-arrow
      variant: primary
    - text: Guides
      link: guides/
      variant: minimal
    - text: Reference
      link: reference/
      variant: minimal
---
{/*
Copyright 2025 Kiruba Sankar Swaminathan. All rights reserved.
This documentation is not open source. It is published at https://kive.sh.
Documentation source is not covered by the public-domain dedication.
*/}


import { CardGrid, LinkCard } from "@astrojs/starlight/components";

<section class="home-lead">

Local full docs for the **kive** engine. New here? Start with the tutorial. Use guides for a single workflow, and reference for flags and schemas.

</section>

**For** teams that manage jobs on a fixed Linux SSH fleet — declare workers and jobs in a bucket, build a catalog, and deploy over SSH/rsync. One project / one bucket. **Not for** baseline OS/package config; a shared platform for many teams; systemd-only single-host supervision; or Kubernetes-native workloads.

## Choose a path

<CardGrid>
  <LinkCard
    title="Tutorial"
    href="start/"
    description="Chapters 1→8 with one hello example. Read in order."
  />
  <LinkCard
    title="Guides"
    href="guides/"
    description="Task → steps → verify. Links out to reference — no schema dumps."
  />
  <LinkCard
    title="Reference"
    href="reference/"
    description="Manifests, CLI flags, KV, hooks. Lookup only."
  />
</CardGrid>

## Jump in

<CardGrid>
  <LinkCard title="First deploy" href="start/02-first-deploy/" description="Get hello running on a worker." />
  <LinkCard title="Prepare a worker" href="guides/prepare-worker/" description="Packages, SSH user, trust, and workers.conf." />
  <LinkCard title="Rolling deploy" href="guides/rolling-deploy/" description="Batch sizes, rollout order, upgrades." />
  <LinkCard title="CLI commands" href="reference/cli/commands/" description="Command index and common flags." />
</CardGrid>
