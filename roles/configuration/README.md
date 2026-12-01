# configuration

Prepares an Ubuntu host for Firedancer. Tag: `configuration`.

- apt sources with a pinned signing key; HWE kernel and tuned; unattended security updates
  without automatic reboots; needrestart never restarts Firedancer
- tuned profile, irqbalance removed, `nohz_full`/`rcu_nocbs` for the tile CPUs via
  `/etc/default/grub.d/99-firedancer.cfg`
- swap off and the installer's swap file removed
- data disks: ext4 on blank disks only, mounted by UUID with `noatime,nofail`
- ufw: deny incoming except SSH; the firedancer role opens its own ports
- optional SSH hardening
- reboot last, only with `configuration_upgrade=true`, when a package or the boot parameters
  need it

| Variable                       | Default                                          | Purpose |
|--------------------------------|--------------------------------------------------|---------|
| `configuration_upgrade`        | `false`                                          | full upgrade and reboot allowed |
| `configuration_apt_mirror`     | `http://archive.ubuntu.com/ubuntu/`              | apt mirror |
| `configuration_apt_keyring`    | `/usr/share/keyrings/ubuntu-archive-keyring.gpg` | key that signs the mirror |
| `configuration_kernel_package` | `linux-generic-hwe-<release>`                    | kernel package; `linux-generic` on non-LTS releases |
| `configuration_tuned_profile`  | `latency-performance`                            | tuned profile |
| `configuration_tile_cpus`      | `""`                                             | cpulist for `nohz_full` and `rcu_nocbs`; empty sets none |
| `configuration_ssh_hardening`  | `false`                                          | key-only SSH, no root login |
| `configuration_disks`          | `[]`                                             | `device` (by-id path) and `mount` per data disk |

Take `configuration_tile_cpus` from `firedancer configure check nohz-full` once Firedancer runs,
and check it again after a layout or cluster change. A disk that already has a partition table is
refused, so a wrong device path fails instead of being formatted.
