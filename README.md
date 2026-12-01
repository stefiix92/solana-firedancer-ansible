# solana-firedancer-ansible

Ansible for a Solana validator running [Firedancer](https://github.com/firedancer-io/firedancer)
v26.11.1 on Ubuntu 24.04, testnet by default. It prepares the host, builds Firedancer from
source, runs it under systemd and monitors it with Prometheus and Alertmanager, which alert to
Telegram. Shell scripts on the operator's machine (the coordinator) watch the validator and move
the staked identity between nodes.

The node never holds the staked identity keypair. Every start comes up on a throwaway key and the
coordinator streams the real one into Firedancer's memory over SSH.

## Layout

```
site.yml                  the playbook: configuration, build, firedancer, monitoring
inventory.example/        copy to inventory/ (git-ignored)
.secrets.example/         copy to .secrets/ (git-ignored): Telegram token, identity keypair
roles/
  configuration/          host: packages, kernel, CPU tuning, swap, disks, firewall, reboot
  firedancer_build/       builds a Firedancer release from source
  firedancer/             config, systemd unit, firewall ports, login banner
  monitoring/             Prometheus, Alertmanager, node_exporter, alert rules
scripts/                  coordinator scripts, run on the operator's machine
```

Each role has a short README with its variables.

## Requirements

Controller:

- ansible-core 2.18 (tested) and the collections in `requirements.yml`
- for the scripts: bash, ssh, curl, jq and the Solana CLI

Node:

- a fresh Ubuntu 24.04 with a sudo user reachable over SSH
- two blank NVMe data disks
- hardware that meets [Firedancer's requirements](https://docs.firedancer.io/guide/getting-started.html)

Tested on an AMD EPYC 9274F (24 cores, 48 threads) with 755 GB RAM, the OS on RAID1 across two
960 GB NVMe, two 3.84 TB Samsung PM9A3 data disks and two 10 GbE Intel X710 ports in a bond.

## First deploy

```sh
ansible-galaxy collection install -r requirements.yml

cp -R inventory.example inventory      # hosts, disks, public keys
mkdir -m 700 -p .secrets
cp .secrets.example/telegram.env .secrets/ && chmod 600 .secrets/telegram.env
```

Fill in `inventory/hosts.yml`, `inventory/host_vars/<host>.yml` and `.secrets/telegram.env`.
Without `inventory/`, Ansible only warns that the host list is empty and does nothing.

```sh
ansible-playbook site.yml -e configuration_upgrade=true
```

`configuration_upgrade=true` allows the full upgrade and the reboot for the HWE kernel. It is safe
here because the new node holds no identity yet.

Once Firedancer runs, set the tile CPUs it suggests and reboot once more to apply them:

```sh
ssh <host> sudo firedancer configure check nohz-full --config /etc/firedancer/config.toml
# set configuration_tile_cpus in host_vars to the list it prints, then:
ansible-playbook site.yml --tags configuration -e configuration_upgrade=true
```

After each start Firedancer loads a snapshot and catches up (about 9 minutes on testnet). The
`FiredancerCatchingUp` alert resolves when it is done. Until the identity is loaded, the node runs
as a non-voting standby.

## Running the playbook

The playbook is idempotent; a second run reports no changes. `--check --diff` previews a run on
a node that is already set up. Each role has a tag:

| Tag             | Role             |
|-----------------|------------------|
| `configuration` | configuration    |
| `build`         | firedancer_build |
| `firedancer`    | firedancer       |
| `monitoring`    | monitoring       |

The playbook never restarts a running Firedancer, and reboots only with
`configuration_upgrade=true`; either one stops the votes of the node holding the identity. It
reports instead:

- `Firedancer config or unit changed...` the new config applies at the next restart
- `Reboot required but not allowed...` a package or new boot parameters need a reboot

Plan both for a maintenance window, after moving the identity to another node.

To upgrade Firedancer, set `firedancer_build_version` and run `--tags build`. The new version is
built next to the old one and `/usr/local/bin/firedancer` switches to it; the running validator
keeps the old binary until it restarts.

## Design

### Keys

Only public keys go into the inventory. `[failover] boot_to_standby` starts Firedancer on a fresh
in-memory key every time: after a crash, a reboot or an upgrade. A node that restarts can therefore
never vote at the same time as the node that holds the identity, and a stolen disk holds no key.
The keypair stays in `.secrets/` on the coordinator; the scripts stream it to the node over SSH
stdin, and with swap off it only exists in Firedancer's memory.

No step needs the vote account's withdraw authority on a node.

### Firedancer

- Full Firedancer, not Frankendancer, which is end-of-life.
- Built from the release tag, since Firedancer ships no binaries. Each version gets its own binary
  under `/opt/firedancer/bin/`.
- The cluster settings (entrypoints, genesis hash, snapshot sources, account limits) come from
  Firedancer's built-in `testnet.toml`/`mainnet.toml` and are written into `config.toml`, instead
  of passing `--testnet`. That way every subcommand reads the same values.
- `ExecStartPre` runs `firedancer configure init all` before every start: huge pages, sysctl,
  bonding, ethtool, IRQ affinity and cpusets don't survive a reboot.
- `provider = "xdp"` instead of `auto`. On i40e NICs with SR-IOV and IOMMU enabled, `auto` may
  pick iavf, which creates VFs and rewrites NIC filters on the link that also carries SSH.

### Storage

| Location              | Holds                                                    |
|-----------------------|----------------------------------------------------------|
| `/mnt/accounts`       | `accounts.db` only                                       |
| `/mnt/firedancer`     | snapshots, shred store, genesis, spill files             |
| OS disk (RAID1)       | vote history, the throwaway key file, logs               |

The accounts database has the most random I/O, so it gets a disk of its own. Vote history and the
throwaway key file stay on the redundant OS disk, so they survive replacing a data disk.

Both data disks are plain ext4 with 4 KiB blocks, `-m 0`, mounted `noatime,nofail` by UUID, with
weekly `fstrim` instead of online discard. The drives keep their 512-byte LBA format. Firedancer
writes snapshots with 512-byte-aligned O_DIRECT and accounts with 4096-byte-aligned O_DIRECT, so a
4 KiB logical sector would break snapshot writes. XFS was left out for the same reason: mkfs.xfs
can pick a 4 KiB sector size on drives that report 4 KiB physical sectors. Disks are addressed by
`/dev/disk/by-id`, and the role refuses a disk that has a partition table.

`nofail` keeps a dead data disk from stopping the boot, so SSH still works. The unit's
`RequiresMountsFor` keeps Firedancer from starting on an empty mount point.

### CPU and kernel

- HWE kernel, for XDP in driver mode.
- tuned `latency-performance`: performance governor, shallow C-states.
- Firedancer pins its tiles to dedicated CPUs. CPU 0 and its sibling are left to the OS and the
  tiles that are not pinned.
- `nohz_full` and `rcu_nocbs` on the tile CPUs stop the scheduler tick and RCU callbacks there.
  Firedancer only checks for these; the configuration role writes them to GRUB. A reboot stays
  pending until `/proc/cmdline` matches.
- irqbalance is removed. It would undo the IRQ affinity Firedancer sets.
- Swap is off.

### Network and firewall

ufw allows SSH (22/tcp), Firedancer's IP echo (8001/tcp) and the failover port (8010/tcp) from
`firedancer_failover_peers`. Firedancer's UDP traffic arrives over XDP and never reaches
netfilter, so ufw does not filter it.

The Firedancer GUI, Prometheus and Alertmanager listen on localhost only:

```sh
ssh -L 8080:127.0.0.1:80 -L 9090:127.0.0.1:9090 -L 9093:127.0.0.1:9093 <host>
```

SSH hardening (keys only, no root login) is in the configuration role but off by default
(`configuration_ssh_hardening`), because on the test host the provider manages SSH.

### Snapshots

Snapshots are not signed. A node that loads a forged one runs on a forged account state, so the
sources are restricted. Firedancer downloads from Jump's snapshot servers, or from gossip peers on
Anza's list of known validators (`allow_any = false`).

On 2026-11-29 the testnet Jump servers timed out and only one known validator served snapshots.
Downloads then fail, retry and slow down the catch-up. More trusted sources would help; see
Known limits.

`firedancer_snapshot_production` makes Firedancer write its own snapshots, so a restart loads from
local disk instead of downloading. Firedancer 26.11 calls the feature unsupported, so it is off by
default.

### Monitoring

Prometheus, Alertmanager and node_exporter come from Ubuntu's packages, so they get security
updates with the OS. Prometheus scrapes Firedancer's metrics endpoint (about 9,500 series) and
node_exporter every 15 s and keeps 15 days locally.

There are 38 alert rules in `roles/monitoring/files/alerts/`, one file per area. Their README
explains the conventions. Each comment says whether a failover would fix the cause, and most
thresholds come from values measured on testnet. Several rules were tuned after false alarms on
the test node. Examples:

- the shred version changes on every restart
- one-shot tiles keep their last backpressure value
- the shred store's NVMe interrupts land on its own CPU

While a restarted node catches up, the alerts a catching-up node raises anyway are inhibited.
Critical alerts repeat every hour, warnings every 4 hours.

The Telegram receiver is written on the node's first run and then left alone. Someone else
running the playbook with their own `telegram.env` can't redirect the node's alerts. To replace
it, run once with `-e monitoring_telegram_overwrite=true`. The bot token is read from a file
(`bot_token_file`), so it is not in `alertmanager.yml`.

The login banner (`/etc/update-motd.d/01-firedancer`) shows the cluster, version, identity and
vote state, with a red warning on the node that holds the staked identity.

### Coordinator scripts

| Script              | Purpose                                                      |
|---------------------|--------------------------------------------------------------|
| `watchdog.sh`       | watches the identity and triggers the failover event         |
| `failover.sh`       | moves the identity to a node                                 |
| `maintenance.sh`    | planned switches, maintenance flags, pausing the watchdog    |
| `validator-info.sh` | publishes the on-chain validator info                        |

Settings are in `scripts/coordinator.env`; copy it from `scripts/coordinator.env.example`.

## Failover

To be written after the failover test on the voting node.

## Switching to mainnet

Set `firedancer_cluster: mainnet`. The cluster values in `roles/firedancer/vars/main.yml` switch
with it. Before that:

- check the hardware against mainnet's requirements; the account index alone grows from 200M to
  1.3B entries
- use a mainnet identity and vote account, and set `RPC_URL` in `coordinator.env`
- after the first start, rerun the nohz-full check, since the tile layout changes (fewer shred
  tiles)

## Known limits

- Monitoring runs on the node it watches, so a dead host can't send its own alert. The
  coordinator's watchdog covers the node that holds the identity. In production, a separate
  monitoring host would scrape all nodes, with Grafana and a dead man's switch to an outside
  service.
- The coordinator is one machine. In production it would be a highly available host, not a
  laptop.
- Snapshot sources are few. More trusted testnet validators, or a mirror of our own, would help.
- No CI. The checks are run by hand: `ansible-playbook --syntax-check`, `promtool check rules`,
  `shellcheck`.
