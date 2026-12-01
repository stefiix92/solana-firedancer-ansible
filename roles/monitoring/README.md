# monitoring

Prometheus, Alertmanager and node_exporter on the node, alerting to Telegram. Tag: `monitoring`.

- Ubuntu's packages, all bound to localhost
- Prometheus scrapes Firedancer (`127.0.0.1:7999`) and node_exporter
- alert rules from `files/alerts/` merged into `/etc/prometheus/alerts.yml`, checked with
  `promtool check rules`
- `alertmanager.yml` assembled from `alertmanager.d/`: routing (`10-routing.yml`, rewritten on
  every run) and the receiver (`20-receiver.yml`, written once), checked with `amtool`

| Variable                        | Default                         | Purpose |
|---------------------------------|---------------------------------|---------|
| `monitoring_scrape_interval`    | `15s`                           | scrape and rule evaluation interval |
| `monitoring_retention_time`     | `15d`                           | local history |
| `monitoring_retention_size`     | `10GB`                          | local history cap |
| `monitoring_telegram_env`       | `.secrets/telegram.env`         | `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID` |
| `monitoring_telegram_overwrite` | `false`                         | replace an existing receiver |

The receiver is written on the node's first run and kept after that, so a run from someone else's
machine can't redirect the alerts. `telegram.env` is only needed for that first run, or with
`monitoring_telegram_overwrite=true`. The bot token goes to `/etc/prometheus/telegram-bot-token`
(root:prometheus, 0640) and never into `alertmanager.yml`.

See `files/alerts/README.md` for how the rule files are merged and checked.
