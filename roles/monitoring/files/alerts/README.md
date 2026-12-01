# Alert rules

One Prometheus rule file per group. The monitoring role merges them in name order into
`/etc/prometheus/alerts.yml` (templates/alerts.yml.j2) and checks the result with
`promtool check rules`. Each file is a complete rule file on its own; the merge drops its
`groups:` line.

Check locally:

    promtool check rules roles/monitoring/files/alerts/*.yml
