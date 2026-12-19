# FilingKit — Hosted Remote SEC EDGAR, Form 4 Insider & XBRL MCP Server

**FilingKit** is a hosted Streamable-HTTP Remote MCP server and matching REST JSON API wrapping **8 live SEC EDGAR endpoints** built directly on official `data.sec.gov` and `efts.sec.gov` filings.

- **Interactive Playground & Free API Key (250 req/mo, no card):** https://filingkit.pages.dev
- **Remote MCP Endpoint (Streamable HTTP):** `https://filingkit.pages.dev/mcp`
- **REST API Base:** `https://filingkit.pages.dev/v1`
- **OpenAPI 3.1 Spec:** https://filingkit.pages.dev/openapi.json
- **Agent Docs (`/llms.txt`):** https://filingkit.pages.dev/llms.txt

## 8 Live SEC EDGAR Tools

| MCP Tool | REST Endpoint | What It Returns |
|---|---|---|
| `resolve_ticker_cik` | `GET /v1/resolve` | Ticker or company name to 10-digit SEC CIK, SIC industry, exchanges, and fiscal year end |
| `recent_filings` | `GET /v1/filings` | Latest 10-K, 10-Q, 8-K, S-1, and DEF 14A filings with direct `sec.gov` document URLs |
| `insider_form4_trades` | `GET /v1/insiders` | Parsed Form 4 raw XML reporting owner, officer/director title, transaction code, shares, and price |
| `xbrl_financials` | `GET /v1/financials` | Normalized US-GAAP annual and quarterly Revenue, Net Income, Margin, Operating Cash Flow, Cash, Assets, and Debt |
| `material_events_8k` | `GET /v1/events8k` | Form 8-K corporate events with SEC Item numbers decoded into plain English |
| `institutional_13d_13g` | `GET /v1/ownership` | Activist Schedule 13D and >=5% passive Schedule 13G ownership filings |
| `compare_financials` | `GET /v1/compare` | Side-by-side annual US-GAAP XBRL comparison across 2–4 public tickers |
| `filing_search` | `GET /v1/search` | Full-text SEC EFTS keyword search across public corporate filings |

## Quick Setup (Cursor / Claude Code / Claude Desktop / VS Code)

1. Generate a free 250 req/mo API key (no card required) at https://filingkit.pages.dev.
2. Add the Remote Streamable-HTTP server to your MCP client configuration:

```json
{
  "mcpServers": {
    "filingkit": {
      "url": "https://filingkit.pages.dev/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_FILINGKIT_API_KEY"
      }
    }
  }
}
```

### Claude Code CLI

```bash
claude mcp add --transport http filingkit https://filingkit.pages.dev/mcp \
  --header "Authorization: Bearer YOUR_FILINGKIT_API_KEY"
```

## Official Data Source

All responses are sourced directly from official U.S. SEC EDGAR public APIs (`data.sec.gov` and `efts.sec.gov`) with edge caching and SEC-compliant request headers.

## License

MIT — Page One Ventures LLC
