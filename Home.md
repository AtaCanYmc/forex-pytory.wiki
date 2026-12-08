# forex-pytory Wiki

`forex-pytory` is a Python library, CLI (`forex-scraper`), and Model Context Protocol server (`forex-mcp`) for extracting structured economic calendar events across Forex, Cryptocurrency, Energy, and Precious Metals markets.

---

## Navigation

- [[CLI Reference|CLI-Reference]] — Terminal flags, date ranges, timezone localization, filtering, exports, and daemon watch mode.
- [[Python SDK|Python-SDK]] — Synchronous scrapers, `AsyncCalendarClient`, `TTLCache`, `export_events`, and `poll_and_notify`.
- [[MCP Server|MCP-Server]] — `forex-mcp` tools, `calendar://{source}/{date}` resources, `PYTORY_MCP_NAMESPACE`, and Claude Desktop / LangChain / n8n recipes.

---

## Supported Markets

| Market | Portal | CLI `--source` |
| :--- | :--- | :--- |
| Forex | ForexFactory | `forex` |
| Crypto | CryptoCraft | `crypto` |
| Energy | EnergyExch | `energy` |
| Metals | MetalsMine | `metals` |

---

## Installation

```bash
# Homebrew
brew install AtaCanYmc/tap/forex-pytory

# uv / pip
pip install forex-pytory
```
