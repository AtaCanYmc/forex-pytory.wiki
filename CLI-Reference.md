# CLI Reference (`forex-scraper`)

## Syntax

```bash
forex-scraper [--source SOURCE] [--date DATE | --start-date START --end-date END] [--delay SECONDS] [--timezone TZ] [--currency CODES] [--impact LEVELS] [--keyword TERMS] [--webhook-url URL] [--webhook-provider PROVIDER] [--telegram-chat-id ID] [--output PATH] [--export-format FMT] [--watch] [--interval SECONDS] [--format FORMAT]
```

## Options

| Flag | Type | Allowed Values | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `--source` | String | `forex`, `crypto`, `energy`, `metals` | `forex` | Financial market calendar to query. |
| `--date` | String | `YYYY-MM-DD` | Today | Specific calendar date to query. |
| `--start-date` | String | `YYYY-MM-DD` | `None` | Start date for range scraping (requires `--end-date`). |
| `--end-date` | String | `YYYY-MM-DD` | `None` | End date for range scraping (requires `--start-date`). |
| `--delay` | Float | `>= 0` | `1.0` | Delay in seconds between consecutive date requests. |
| `--timezone` | String | `UTC`, `local`, IANA name | `None` | Normalize event timestamps into the target timezone. |
| `--currency` | String | Comma-separated codes | `None` | Filter events by currency (e.g. `USD,EUR`). |
| `--impact` | String | `high`, `medium`, `low`, `holiday` | `None` | Filter events by impact level. |
| `--keyword` | String | Comma-separated terms | `None` | Filter events by keyword in event title. |
| `--webhook-url` | String | HTTP/HTTPS URL | `None` | Push filtered events to a webhook endpoint. |
| `--webhook-provider` | String | `generic`, `slack`, `discord`, `telegram` | `generic` | Webhook payload format. |
| `--telegram-chat-id` | String | Chat ID | `None` | Telegram `chat_id` for `telegram` provider. |
| `--output` | String | File path | `None` | Export events to `csv`, `parquet`, or `sqlite`. |
| `--export-format` | String | `csv`, `parquet`, `sqlite` | Inferred | Explicit export format override. |
| `--watch` | Flag | N/A | `False` | Poll continuously and dispatch webhook alerts on diffs. |
| `--interval` | Float | `> 0` | `60.0` | Polling interval in seconds when `--watch` is enabled. |
| `--format` | String | `json`, `table` | `json` | Output formatting style. |

## Examples

```bash
# Rich table in UTC
forex-scraper --source forex --timezone UTC --format table

# Historical date range exported to SQLite
forex-scraper --source forex --start-date 2026-09-14 --end-date 2026-09-16 --currency USD,EUR --impact high --output events.sqlite

# Background daemon polling with Slack alerts
forex-scraper --source forex --currency USD --impact high --watch --interval 60 --webhook-url https://hooks.slack.com/services/T00/B00/XXX --webhook-provider slack
```
