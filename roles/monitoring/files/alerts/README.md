# Alert rules

One Prometheus rule file per group. The monitoring role merges them in name order into
`/etc/prometheus/alerts.yml` (templates/alerts.yml.j2) and checks the result with
`promtool check rules`. Each file is a complete rule file on its own; the merge drops its
`groups:` line.

Alerts are for operators. The failover decision belongs to the coordinator's watchdog, and
"Failover: yes/no" in a comment says whether moving the identity would fix the cause.

"Measured" values are testnet baselines from when the thresholds were set. Slots are 400 ms,
150 per minute. A validator is delinquent once its last vote is 128 slots (~50 s) behind.

Check locally:

    promtool check rules roles/monitoring/files/alerts/*.yml
