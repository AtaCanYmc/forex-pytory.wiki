# MCP Server (`forex-mcp`)

`forex-mcp` exposes an `asyncio` Model Context Protocol server over `stdio`.

## Tool: `fetch_economic_events` (or `{PYTORY_MCP_NAMESPACE}_fetch_economic_events`)

| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `source` | String | Yes | `forex`, `crypto`, `energy`, or `metals`. |
| `date` | String | No | Single date in `YYYY-MM-DD` format (default: today). |
| `start_date` | String | No | Range start date in `YYYY-MM-DD` format (requires `end_date`). |
| `end_date` | String | No | Range end date in `YYYY-MM-DD` format (requires `start_date`). |
| `delay` | Number | No | Seconds between consecutive date requests (default: `1.0`). |
| `timezone` | String | No | Target timezone (`UTC`, `local`, or IANA name). |
| `currency` | String | No | Comma-separated currency filter (e.g. `USD,EUR`). |
| `impact` | String | No | Comma-separated impact filter (e.g. `high,medium`). |
| `keyword` | String | No | Comma-separated event keyword filter (e.g. `CPI,FOMC`). |

## Resource Template: `calendar://{source}/{date}`

- `calendar://forex/today`
- `calendar://crypto/2026-05-20`

## Claude Desktop (`claude_desktop_config.json`)

```json
{
  "mcpServers": {
    "forex-pytory": {
      "command": "uvx",
      "args": ["forex-pytory", "forex-mcp"],
      "env": {
        "PYTORY_MCP_NAMESPACE": "ffcal"
      }
    }
  }
}
```
