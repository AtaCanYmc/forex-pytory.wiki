# Python SDK

## Async Client & TTL Caching

```python
import asyncio
from datetime import date
from pathlib import Path
from forex_pytory.core.scraper import AsyncCalendarClient


async def main():
    client = AsyncCalendarClient(
        max_concurrency=4,
        cache_ttl=300,
        cache_dir=Path(".cache/forex"),
    )
    events = await client.get_records(
        source="forex",
        timezone="UTC",
        currencies=["USD", "EUR"],
        impacts=["high"],
    )
    range_events = await client.get_records_range(
        source="crypto",
        start_date=date(2026, 9, 14),
        end_date=date(2026, 9, 16),
        delay=1.0,
        timezone="local",
    )
    print(f"Today: {len(events)}, Range: {len(range_events)}")


asyncio.run(main())
```

## Export & Storage Adapters

```python
from forex_pytory.core.export import export_events

export_events(events, "out/events.csv")
export_events(events, "out/events.parquet")
export_events(events, "out/events.sqlite")
```

## Scheduled Daemon & Diff Alerts

```python
import asyncio
from forex_pytory.core.daemon import poll_and_notify

asyncio.run(
    poll_and_notify(
        source="forex",
        currencies=["USD", "EUR"],
        impacts=["high"],
        webhook_url="https://hooks.slack.com/services/T00/B00/XXX",
        webhook_provider="slack",
        interval_seconds=60.0,
    )
)
```
