# Alerting

LogLynx alerting watches recent traffic and sends notifications when a rule crosses its threshold. Configure it from the `/alerts` page.

## Environment

```bash
ALERTS_ENABLED=true
ALERTS_EVAL_INTERVAL=30s
```

`ALERTS_ENABLED=false` keeps stored rules and channels but stops evaluation. `ALERTS_EVAL_INTERVAL` controls how often rules are evaluated; cooldowns shorter than this interval cannot fire more frequently than the evaluator runs.

## Rules

Rules define what LogLynx should watch:

- Metric: traffic, errors, response time, bandwidth, or matching request groups.
- Window: recent period used for calculation.
- Operator and threshold: when the rule becomes active.
- Severity: used in notifications and Discord mention policy.
- Cooldown: minimum time between repeated notifications for the same rule/group.

If ingestion is running, heavy dashboard and alert-related reads can be temporarily unavailable so the import can finish safely.

## Channels

Supported notification channels:

- Discord
- Email over SMTP
- Telegram
- Generic HTTPS webhook

Channels can be marked as default for new rules. Existing rules can be assigned to channels from the `Assignments` tab.

## Discord

Discord channels use a webhook URL. The mention policy controls `@everyone` usage:

- `never`: never mention everyone.
- `critical`: mention everyone only for critical alerts.
- `always`: mention everyone for every alert on that channel.

Use `never` unless you explicitly want broad notifications.

## Email

Email uses SMTP host, port, username, password, sender, and recipients. When editing a channel, leaving the password field empty preserves the existing password.

## Telegram

Telegram uses a bot token and chat ID. When editing a channel, leaving the bot token field empty preserves the existing token.

## Webhook

Generic webhook channels support `POST` and `PUT` to HTTPS URLs only. Notifications include structured rule, severity, group, threshold, window, cooldown, and trigger time details.

## Notification Content

Notifications are designed to be readable without opening the dashboard. They include the rule name, severity, matching group when present, measured value, threshold, evaluation window, cooldown, and timestamp.
