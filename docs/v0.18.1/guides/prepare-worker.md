---
title: Prepare a worker
---
<!--
Copyright 2025 Kiruba Sankar Swaminathan. All rights reserved.
This documentation is not open source. It is published at https://kive.sh.
Documentation source is not covered by the public-domain dedication.
-->


Provision a Linux SSH host so kive can deploy to it. Use this before your first deploy, or when adding hosts later.

For host OS reboot after a worker is already in service, see [worker-reboot](/guides/worker-reboot).

---

## When to use

- You have a new Linux machine (VM or bare metal) and want it ready for **`kive deploy`** / **`kive run_command`**.
- A tutorial or day-2 flow told you to “add a worker” and you need the host-side checklist.

**Prerequisites:** an initialized bucket (`kive init`) on the CLI host, or follow [First deploy](/start/02-first-deploy) in parallel.

---

## What a worker is

A worker is an **agentless** SSH target listed in **`workspace/workers.conf`**. Kive does not install a daemon on the host. Deploy rsyncs job trees under **`/opt/kive/<bucket_id>/`** and runs Makefile targets over SSH.

Default SSH settings in **`kive.conf`**: user **`agent`**, key file **`secrets/worker.key`**, port **`22`**, **`use_sudo(false)`** (rootless Podman).

---

## Prerequisites on the worker

| Requirement | Detail |
|-------------|--------|
| **OS** | Linux |
| **On `PATH`** | `python3`, `make`, `rsync`, `bash`, `timeout`, `podman` |
| **Rootless (default)** | **`ssh.use_sudo(false)`**: deploy user uid **1000** owns **`/opt/kive`**; Quadlet runs as **`systemctl --user`** |
| **Rootful (optional)** | **`ssh.use_sudo(true)`**: `sudo` on `PATH`, passwordless **`sudo rsync`**, and system Podman units |

**`kive worker setup`** installs missing packages, enables `podman.service` and `podman.socket`, creates **`/opt/kive`** owned by **`ssh.user`**, and applies the host profile. Setup always runs as root (`sudo -n` when the SSH user is not root). The SSH user needs passwordless sudo for setup unless it is already root. The install is idempotent: a worker that already has every tool is left alone, and an unchanged profile does not restart `user@1000`.

**`kive deploy`** installs missing packages and writes the profile from `kive.conf` before the generation bump (same as **`kive worker setup`**). A setup failure stops with a **Worker prerequisite error** and does not change the generation. Run **`kive worker setup`** ahead of time to pre-warm hosts, or install tools by hand if you prefer. A dry-run does not SSH for setup.

```text
host_profile {
  overcommit_memory(2);
  overcommit_ratio(80);
};
```

Omit the block for mode `2` and ratio `80`. `0` and `1` are real modes. `overcommit_memory("unmanaged")` writes the shared sysctls, limits, and hugepages, and leaves `vm.overcommit_memory` unchanged so several buckets can share one lab worker. Every bucket on that worker must use `"unmanaged"`. A job `host_profile` block lists requirements. On a shared worker an overcommit miss is a warning. A missing sysctl still refuses the deploy.

### Optional tools

| Tool | When needed |
|------|-------------|
| Docker + `docker compose` | Compose job scaffolds |
| `lsblk`, `df` | Disk volumes in **`kive worker facts`** output |
| `sar` / `mpstat` / `iostat` / `pidstat` | Richer **`kive worker sysstat`** (missing tools report `STATUS=missing`) |

---

## Steps

Replace `10.0.0.1` with your worker address.

### 1 — Packages

**`kive worker setup`** pins **`ssh-keyscan`** keys for workers not yet in **`known_hosts`**, then installs only the packages for missing commands. You can run **`kive worker trust`** first from a trusted network, or install packages by hand instead.

Debian / Ubuntu and RHEL-family: `python3`, `make`, `rsync`, `bash`, `coreutils` (`timeout`), `podman`, and `sudo` when `ssh.use_sudo` is true. Setup enables **`podman.service`** and **`podman.socket`** when they are not already enabled. RHEL-family hosts also require the Quadlet generator at `/usr/lib/systemd/system-generators/podman-system-generator`, create `/etc/containers/systemd` when it is missing, and require cgroup v2.

Confirm after setup:

```bash
command -v python3 make rsync bash timeout podman
```

### 2 — Create the deploy user

Default user is **`agent`**. Create that user before **`kive worker setup`** so setup can `chown` **`/opt/kive`** to it. With **`use_sudo(true)`**, grant passwordless sudo so rsync and remote commands can write under **`/opt/kive`**:

```bash
sudo useradd -m -s /bin/bash agent
echo 'agent ALL=(ALL) NOPASSWD:ALL' | sudo tee /etc/sudoers.d/agent
sudo chmod 440 /etc/sudoers.d/agent
```

Narrow the sudoers rule in production if your policy requires it; kive still needs **`sudo rsync`** (and sudo for other remote steps) when sudo is enabled.

If you set **`use_sudo(false)`**, the SSH user must own or otherwise write **`/opt/kive`** without sudo. That flag selects rootless Podman. Quadlet units are user units (`systemctl --user`), not root's Podman.

Rootless Podman still needs host prep that setup does not do:

- The deploy user is uid and gid **1000**, matching job `runAsUser: 1000`, when you use the default **`agent`** account on a fresh host.
- Linger is on for uid 1000, or the user manager stops when the SSH session ends. When passwordless sudo works, `make start` runs `sudo -n loginctl enable-linger 1000` and starts `user@1000.service` itself. Otherwise run `sudo loginctl enable-linger 1000` once as root.
- **`kive worker setup`** writes `/etc/sysctl.d/99-kive.conf`, `/etc/systemd/system/user@.service.d/99-kive-limits.conf`, `kive-thp.service`, and `/opt/kive/host-profile`. Run setup on every worker after bucket init, or after changing `host_profile` in `kive.conf`. Deploy refuses to roll out when `/opt/kive/host-profile` is missing or does not match this kive version for a job that has a `host_profile` block or `kube` `nofile`, `nproc`, `memlock`, or `thp`. `make start` still fails fast when the user manager limits are too low for a unit.
- `/etc/subuid` and `/etc/subgid` include the user.

Host sysctl, transparent hugepages, and nft metrics ACLs are applied by setup when you run it. **`kive_node_agent`** runs on a rootless bucket (eBPF topology is off). A **keepalived VIP** needs host root: set **`ssh.use_sudo(true)`**, leave the VIP unset, or declare **`host_root`** on the job so **`kive build`** fails early. `runAsUser: 0` inside rootless Podman is not host root.

### 3 — Authorize the CLI host key

On the worker, as `agent` (or your `ssh.user`):

```bash
mkdir -p ~/.ssh && chmod 700 ~/.ssh
# paste the CLI host public key:
echo 'ssh-ed25519 AAAA... comment' >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

### 4 — Configure the bucket SSH client

On the CLI host, inside the bucket:

```bash
cp ~/.ssh/id_ed25519 secrets/worker.key
chmod 600 secrets/worker.key
```

Edit **`kive.conf`** if the user or key name differ from the defaults:

```text
ssh {
  user("agent");
  key("worker.key");
};
ssh {
  use_sudo(false);
};
```

### 5 — Register the worker

Edit **`workspace/workers.conf`**:

```text
worker {
  host("10.0.0.1");
  labels("worker");
  memory("4096 mb");
  cpu("2000 mhz");
};
```

`memory` and `cpu` are required when the host will run allocated jobs. You can fill them from the live host in step 8.

### 6 — Smoke-test SSH

```bash
ssh -i secrets/worker.key agent@10.0.0.1 echo ok
```

### 7 — Pin the host key (optional)

```bash
kive worker trust
```

Deploy and setup pin unpinned workers automatically. Use explicit trust when you want to validate fingerprints before deploy. Run setup before the first deploy if you prefer to pre-warm:

```bash
kive worker setup
```

Run from a trusted network. After a worker reinstall or host-key rotation, re-pin only after verifying the new key out-of-band:

```bash
kive worker trust -w 10.0.0.1 --force
```

### 8 — Optional: fill capacity from the host

```bash
kive worker facts --generate-workers > workspace/workers.conf
```

This merges probed **`memory`** / **`cpu`** into `workers.conf`. Then **`kive build`**.

---

## Verify

```bash
kive worker uptime --workers 10.0.0.1
kive run_command "python3 --version && make --version | head -1 && rsync --version | head -1" --workers 10.0.0.1
```

Then build and deploy as usual ([First deploy](/start/02-first-deploy)). If deploy fails with a **Worker prerequisite error**, install packages manually or retry **`kive worker setup`**: unsupported OS, setup sudo asked for a password, or a RHEL host is not on cgroup v2.

To add more hosts later, repeat steps 1–7 (or trust only the new IP).

---

## Related

- [First deploy (tutorial)](/start/02-first-deploy)
- [Worker reboot](/guides/worker-reboot)
