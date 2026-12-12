# Finzvitnist MCP server — Ukrainian company data for AI assistants

Remote [Model Context Protocol](https://modelcontextprotocol.io) server of **[Finzvitnist](https://finzvitnist.com.ua)** (finzvitnist.com.ua): financial statements, owners, registers and due-diligence checks of **500,000+ Ukrainian companies**, built from official open government data.

- **Server URL:** `https://finzvitnist.com.ua/mcp`
- **Transport:** Streamable HTTP
- **Authentication:** none — open data, read-only
- **Docs:** <https://finzvitnist.com.ua/en/mcp-info> (Ukrainian: <https://finzvitnist.com.ua/mcp-info>)
- **MCP Registry:** `ua.com.finzvitnist/companies`

## Try it on Glama

[![Finzvitnist MCP connector](https://glama.ai/mcp/connectors/ua.com.finzvitnist/companies/badges/score.svg)](https://glama.ai/mcp/connectors/ua.com.finzvitnist/companies)
[![M8ven Score](https://m8ven.ai/badge/mcp/tikhonovd1981-finzvitnist-mcp-7a38t7?v=a8ff4761cad8755e95d9025043ee61a9)](https://m8ven.ai/mcp/tikhonovd1981-finzvitnist-mcp-7a38t7?s=readme)

On the [Glama listing](https://glama.ai/mcp/connectors/ua.com.finzvitnist/companies) you can browse the server's tools, check its quality score and test it online with [MCP Inspector](https://glama.ai/mcp/inspector) before connecting it to your client.

## Connect

**Claude Code**

```bash
claude mcp add --transport http finzvitnist https://finzvitnist.com.ua/mcp
```

**Cursor** — `~/.cursor/mcp.json`

```json
{
  "mcpServers": {
    "finzvitnist": { "url": "https://finzvitnist.com.ua/mcp" }
  }
}
```

**VS Code** — `.vscode/mcp.json`

```json
{
  "servers": {
    "finzvitnist": { "type": "http", "url": "https://finzvitnist.com.ua/mcp" }
  }
}
```

**Claude Desktop / claude.ai** — Settings → Connectors → Add custom connector → URL `https://finzvitnist.com.ua/mcp`.

**ChatGPT** — Settings → Apps & Connectors → Advanced → Developer mode → Create: MCP server URL `https://finzvitnist.com.ua/mcp`, Authentication: No authentication.

Clients that only support local (stdio) servers can use a bridge: `npx mcp-remote https://finzvitnist.com.ua/mcp`.

## Tools (8)

| Tool | What it returns |
|---|---|
| `search_companies` | Find a company by name, brand or EDRPOU code (8-digit Ukrainian company ID) |
| `get_company` | Company profile: activity code (KVED), region, size, register status, 0–100 health score, key figures for recent years and the latest quarter |
| `get_financials` | Statement figures by year and quarter: revenue, gross/operating/net profit, assets, liabilities, cash, employees, payroll, taxes, cash flows |
| `get_checks` | Due diligence: Unified State Register status, bankruptcy, register of debtors, sanctions, VAT, customs, court hearings, inspections |
| `get_owners` | Head, founders with shares, ultimate beneficial owners, 5%+ shareholders, parent and subsidiary companies |
| `get_procurement` | Public money: Prozorro contracts as a supplier, State Treasury payments, Prozorro.Sale auctions |
| `search_people` | Companies where a person with a given full name is the head, a founder or a beneficial owner |
| `get_rankings` | Top companies by revenue, profit, assets, growth, employees, taxes paid, wages — by industry section and size |

Amounts are in thousands of UAH; interim periods (Q1, H1, 9 months) are cumulative from the start of the year.

## Example prompts

- “How did Ukrnafta's revenue and profit change over the last three years and in 9M 2026?”
- “Check counterparty 00135390: any bankruptcy, debts, sanctions or court cases?”
- “Who owns Nova Poshta and who are its beneficial owners?”
- “Top 10 construction companies in Ukraine by 2025 revenue.”

## Limits

Up to 200 tool calls a day per IP address. The server is not meant for bulk downloads. The health score is an automatic estimate, not a credit rating; people are matched by full name only.

## Data sources

State Statistics Service of Ukraine (financial statements), Unified State Register (Ministry of Justice), Prozorro, E-data (State Treasury), State Judicial Administration, State Tax Service and other official open registers, as published.

## On the website

- [Company pages](https://finzvitnist.com.ua/en/c/31316718) — `https://finzvitnist.com.ua/en/c/{EDRPOU}`
- [Top companies of Ukraine](https://finzvitnist.com.ua/en/top)
- [Industries](https://finzvitnist.com.ua/en/sectors) and [regions](https://finzvitnist.com.ua/en/regions)
- [Check an employer before a job interview](https://finzvitnist.com.ua/robotodavets) (Ukrainian)
- [FinZvitnist AI](https://finzvitnist.com.ua/en/ai) — ask questions about companies on the site
- [Data and methodology](https://finzvitnist.com.ua/en/about)
- [llms.txt](https://finzvitnist.com.ua/llms.txt)

## License

This repository (docs and `server.json`) is MIT-licensed. The data are official Ukrainian open data; see the website for terms.
