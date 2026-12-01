# firedancer

Configures and runs Firedancer under systemd. Tag: `firedancer`. Needs the binary from
firedancer_build.

- system user `firedancer` and the data, state and log directories
- `/etc/firedancer/config.toml` with the cluster's values from `vars/main.yml`
- `junk-identity.json`, an unstaked key for `[paths.identity_key]`, which a live cluster requires;
  with `boot_to_standby` Firedancer boots under a new in-memory key instead
- systemd unit: `firedancer configure init all` before every start, then `firedancer run`
- logrotate, ufw rules for IP echo (8001/tcp) and failover peers (8010/tcp), login banner

The role starts a stopped Firedancer but never restarts a running one. A changed config or unit
only prints a reminder; it applies at the next restart.

| Variable                         | Default                     | Purpose |
|----------------------------------|-----------------------------|---------|
| `firedancer_cluster`             | `testnet`                   | `testnet` or `mainnet` |
| `firedancer_vote_account`        | `""`                        | vote account public key; empty runs a non-voting node |
| `firedancer_identity_pubkey`     | `""`                        | staked identity public key, for the login banner |
| `firedancer_user`                | `firedancer`                | user Firedancer drops to |
| `firedancer_interface`           | default route's interface   | interface for XDP |
| `firedancer_gui_listen_address`  | `127.0.0.1`                 | GUI address |
| `firedancer_gui_listen_port`     | `80`                        | GUI port |
| `firedancer_snapshot_production` | `false`                     | write local snapshots (unsupported in 26.11) |
| `firedancer_failover_peers`      | `[]`                        | IPs allowed on 8010/tcp for `failover promote` |
| `firedancer_accounts_dir`        | `/mnt/accounts`             | `accounts.db` |
| `firedancer_base_dir`            | `/mnt/firedancer`           | snapshots, shred store, genesis |
| `firedancer_state_dir`           | `/var/lib/firedancer`       | vote history, `junk-identity.json` |
| `firedancer_log_dir`             | `/var/log/firedancer`       | logs |

The cluster's entrypoints, genesis hash, snapshot sources and known validators live in
`firedancer_clusters` in `vars/main.yml`, copied from Firedancer's built-in cluster configs.
