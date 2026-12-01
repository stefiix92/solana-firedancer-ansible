# solana-firedancer-ansible

Ansible playbook to deploy and monitor a Solana validator running
[Firedancer](https://github.com/firedancer-io/firedancer), with a design for failing over between
nodes.

- Prepares an Ubuntu host: kernel, CPU isolation, data disks, firewall.
- Builds Firedancer from a release tag and runs it under systemd.
- Monitors it with Prometheus and Alertmanager, with alerts sent to Telegram.
- Keeps the staked identity keypair off the node. It stays on the machine that runs Ansible and
  is streamed over SSH into Firedancer's memory.
- Comes with a failover design ([FAILOVER.md](FAILOVER.md)): when to move the identity to a
  standby node, and how to do it without two nodes signing at once.

Testnet is the default; mainnet is one variable away.

## Contents

- [Requirements](#requirements)
- [Quick start](#quick-start)
- [Configuration](#configuration)
- [Usage](#usage)
- [How it works](#how-it-works)
- [Failover](#failover)
- [Mainnet](#mainnet)
- [Limitations](#limitations)

## Requirements

Coordinator (the machine that runs Ansible and holds the identity keypair):

- ansible-core (tested with 2.18) and the collections in `requirements.yml`
- the Solana CLI, for the keys and the vote account

Validator node:

- Ubuntu LTS (tested on 24.04) with a sudo user reachable over SSH
- hardware that meets [Firedancer's requirements](https://docs.firedancer.io/guide/getting-started.html)
- blank NVMe disks for Firedancer's data: two recommended, one works (see [Storage](#storage))

## Quick start

1. Install the collections:

   ```sh
   ansible-galaxy collection install -r requirements.yml
   ```

2. Create the inventory and the secrets directory. Both are git-ignored.

   ```sh
   cp -R inventory.example inventory
   mkdir -m 700 -p .secrets
   cp .secrets.example/telegram.env .secrets/ && chmod 600 .secrets/telegram.env
   ```

   Fill in `inventory/hosts.yml`, `inventory/host_vars/<host>.yml` and `.secrets/telegram.env`.
   The staked identity keypair goes to `.secrets/validator-keypair.json`.

3. Deploy:

   ```sh
   ansible-playbook site.yml -e configuration_upgrade=true
   ```

   `configuration_upgrade=true` allows a full package upgrade and the reboot into the new kernel.
   Use it only while the node holds no staked identity.

4. Isolate the CPUs Firedancer pins its tiles to. Ask Firedancer for the list:

   ```sh
   ssh <host> sudo firedancer configure check nohz-full --config /etc/firedancer/config.toml
   ```

   Set `configuration_tile_cpus` in the host's vars to that list, then reboot into it:

   ```sh
   ansible-playbook site.yml --tags configuration -e configuration_upgrade=true
   ```

5. Firedancer loads a snapshot, catches up and runs as a non-voting standby. Once the
   `FiredancerCatchingUp` alert has resolved, load the staked identity. The keypair goes over SSH
   into Firedancer's stdin and never touches the node's disk:

   ```sh
   ssh <host> sudo -n firedancer failover takeover - --yes \
     --config /etc/firedancer/config.toml < .secrets/validator-keypair.json
   ```

   `takeover` is the command for a first load, when no node runs the identity yet. Run it on one
   node only. Load it again after every restart (see [Identity keys](#identity-keys)).

## Configuration

Settings that differ between hosts go into `inventory/host_vars/<host>.yml`:

| Variable                     | Default    | Description                                          |
|------------------------------|------------|------------------------------------------------------|
| `firedancer_cluster`         | `testnet`  | `testnet` or `mainnet`                               |
| `firedancer_vote_account`    | `""`       | vote account public key; empty for a non-voting node |
| `firedancer_identity_pubkey` | `""`       | staked identity public key, for the login banner     |
| `firedancer_build_version`   | `v26.11.1` | Firedancer release tag                               |
| `configuration_disks`        | `[]`       | data disks: by-id `device` and `mount`               |
| `configuration_tile_cpus`    | `""`       | CPUs booted with `nohz_full` and `rcu_nocbs`         |
| `configuration_upgrade`      | `false`    | allow a full upgrade and a reboot                    |

Every other variable and its default are in the role's `defaults/main.yml`.

## Usage

Run the whole playbook, or a single role by its tag:

```sh
ansible-playbook site.yml --tags firedancer
```

| Tag             | Role               | Does                                                 |
|-----------------|--------------------|------------------------------------------------------|
| `configuration` | `configuration`    | packages, kernel, CPU tuning, swap, disks, firewall  |
| `build`         | `firedancer_build` | builds a Firedancer release from source              |
| `firedancer`    | `firedancer`       | config, systemd unit, firewall ports, login banner   |
| `monitoring`    | `monitoring`       | Prometheus, Alertmanager, node_exporter, alert rules |

Runs are idempotent: a second run changes nothing. `--check --diff` previews a run on a node that
is already set up.

### Restarts and reboots

The playbook never restarts a running Firedancer, and reboots only with
`configuration_upgrade=true`, because either one stops the votes of the node that holds the
identity. It reports what is pending instead:

- `Firedancer config or unit changed...`: the change applies at the next restart.
- `Reboot required but not allowed...`: a package or new boot parameters need a reboot.

Move the identity to another node before doing either (see [FAILOVER.md](FAILOVER.md)).

### Upgrading Firedancer

Set `firedancer_build_version` and run `--tags build`. The release is built next to the current
one and `/usr/local/bin/firedancer` switches to it. The running validator keeps the old binary
until it restarts. Old binaries stay, so a rollback is setting the previous version again.

Firedancer refuses config keys it does not know. Before switching releases, compare
`roles/firedancer/templates/config.toml.j2` and the cluster values in
`roles/firedancer/vars/main.yml` with the new release's `default.toml` and cluster configs.

## How it works

### Identity keys

The staked identity keypair never goes to a validator node. It stays in
`.secrets/validator-keypair.json` on the coordinator, and the inventory holds only public keys.

Firedancer runs with `[failover] boot_to_standby = true`. On every start, whether after a crash, a
reboot or an upgrade, it generates a new unstaked key in memory and boots under it, without
voting. A restarted node therefore can't vote alongside the node that holds the identity.
The staked identity is loaded by piping the keypair over SSH into `firedancer failover`, which
reads it from stdin. Swap is off, so the key lives only in Firedancer's memory.

Firedancer still requires `[paths.identity_key]` on a live cluster, so the role creates an
unstaked `/var/lib/firedancer/junk-identity.json` for it. Firedancer never boots under that key.

No step needs the vote account's withdraw authority on a node.

### Storage

| Location          | Holds                                        |
|-------------------|----------------------------------------------|
| `/mnt/accounts`   | `accounts.db`                                |
| `/mnt/firedancer` | snapshots, shred store, genesis, spill files |
| OS disk           | vote history, `junk-identity.json`, logs     |

The accounts database does the most random I/O, so it gets a disk of its own. With one data disk,
mount it at `/mnt/firedancer` and set `firedancer_accounts_dir: /mnt/firedancer/accounts`. Vote
history stays on the OS disk, so replacing a data disk doesn't lose it.

Data disks get ext4 with 4 KiB blocks and `-m 0`, mounted `noatime,nofail` by UUID, with weekly
`fstrim` instead of online discard. They keep their 512-byte LBA format: Firedancer writes
snapshots with 512-byte-aligned `O_DIRECT`, which fails on a 4 KiB logical sector. That also
rules out XFS, whose `mkfs` may choose 4 KiB sectors on drives that report 4 KiB physical
sectors. Disks are named by `/dev/disk/by-id`, and a disk that already has a partition table is
refused, so a wrong path fails instead of being formatted.

`nofail` lets the host boot with a dead data disk, so SSH still works. `RequiresMountsFor` in the
unit keeps Firedancer from starting on an empty mount point.

### CPU and kernel

- The HWE kernel of the LTS release, for XDP in driver mode.
- tuned `latency-performance`: performance governor, shallow C-states.
- `nohz_full` and `rcu_nocbs` on the tile CPUs stop the scheduler tick and RCU callbacks there.
  Firedancer only checks for them; the configuration role sets them in GRUB. A reboot stays
  pending until `/proc/cmdline` matches.
- irqbalance is removed, since it would undo the IRQ affinity Firedancer sets.
- `ExecStartPre` runs `firedancer configure init all` before every start, because huge pages,
  sysctls, bonding, ethtool settings, IRQ affinity and cpusets don't survive a reboot.

### Network

ufw allows SSH (22/tcp), Firedancer's IP echo (8001/tcp) and the failover port (8010/tcp) from
`firedancer_failover_peers`. Firedancer receives its UDP traffic over XDP, before netfilter, so
ufw does not filter it.

`[net] provider` is `xdp` instead of `auto`. On i40e NICs with SR-IOV and IOMMU enabled, `auto`
may pick iavf, which creates VFs and rewrites NIC filters on the link that also carries SSH.

The Firedancer GUI, Prometheus and Alertmanager listen on localhost only. Reach them through SSH:

```sh
ssh -L 8080:127.0.0.1:80 -L 9090:127.0.0.1:9090 -L 9093:127.0.0.1:9093 <host>
```

SSH hardening (keys only, no root login) is available but off by default
(`configuration_ssh_hardening`), for hosts whose SSH setup is managed by the provider.

### Snapshots

Snapshots are not signed, and a node that loads a forged one runs on forged account state. The
sources are therefore restricted to the cluster's snapshot servers and to gossip peers on its
list of known validators (`allow_any = false`). The cluster values come from Firedancer's
built-in cluster configs and are written into `config.toml`, so every Firedancer subcommand reads
the same values.

`firedancer_snapshot_production` makes the node write its own snapshots, so a restart loads from
local disk instead of downloading one. Firedancer 26.11 marks the feature unsupported, so it is
off by default.

### Monitoring

Prometheus, Alertmanager and node_exporter come from Ubuntu's packages, so they get security
updates with the OS. Prometheus scrapes Firedancer and node_exporter every 15 s and keeps 15 days
of data.

The alert rules live in `roles/monitoring/files/alerts/`, one file per area, and are merged into
one file on the node. Each rule's comment says what it means, whether a failover helps, and the
measured baseline behind its threshold; see
[the alerts README](roles/monitoring/files/alerts/README.md).
Alerts that a catching-up node raises anyway are inhibited while it catches up. Critical alerts
repeat every hour, warnings every 4 hours.

The Telegram receiver is written on the node's first run and left alone after that, so a run with
another `telegram.env` can't redirect the alerts. To replace it, run once with
`-e monitoring_telegram_overwrite=true`. The bot token is read from a file on the node and never
appears in `alertmanager.yml`.

The login banner shows the cluster, the Firedancer version, the identity and the vote state, with
a warning on the node that holds the staked identity.

## Failover

Firedancer moves an identity between running validators itself, with
[`firedancer failover`](https://docs.firedancer.io/guide/failover.html). [FAILOVER.md](FAILOVER.md)
describes a model for deciding when to use it: a watchdog on the coordinator checks through
several RPC providers whether the vote account's votes land, and moves the identity to a standby
node when they stop. The coordinator itself is a design and not part of this repository.

The playbook already sets up the nodes for it:

- `boot_to_standby`: every start comes up under a junk key, so a restarted node never signs
  alongside the node that holds the identity
- the failover port, 8010/tcp, open to the nodes in `firedancer_failover_peers`
- alerts to Telegram, each saying whether a failover would fix its cause

## Mainnet

Set `firedancer_cluster: mainnet`; the cluster values in `roles/firedancer/vars/main.yml` switch
with it. Before that:

- Check the hardware against mainnet's requirements. The account index alone grows from 200M to
  1.3B entries.
- Use a mainnet identity and vote account.
- After the first start, run the nohz-full check again, since the tile layout changes.
