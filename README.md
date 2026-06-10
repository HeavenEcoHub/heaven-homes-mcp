# Heaven Homes — MCP Server

> Global real-estate marketplace as a Model Context Protocol server. Search property in **190+ countries**, find verified agents, and pull live city market summaries from any MCP-compatible AI client (Claude Desktop, Cursor, Cline, ChatGPT GPTs, Perplexity).

**Hosted endpoint** — no install, no API key:

```
https://heavenhomeshub.com/mcp
```

Transport: streamable HTTP (JSON-RPC 2.0).
Protocol version: `2025-06-18`.

---

## Tools

| Tool | What it does |
|---|---|
| `search_properties` | Search worldwide listings. Filters: `country` (ISO-2), `city`, `intent` (buy/rent/stay/invest), `min_bedrooms`, `max_price`, `limit`. |
| `get_property` | Full detail for one property by id. |
| `find_agents` | Find verified real-estate agents in a country (+ optional city). |
| `list_cities` | Curated cities Heaven Homes covers — name, slug, region, population, blurb. |
| `get_market_summary` | Editorial market context + live listing count + heavenhomeshub.com URL the client can show the user. |

## Add to Claude Desktop

In `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "heaven-homes": {
      "url": "https://heavenhomeshub.com/mcp"
    }
  }
}
```

Restart Claude Desktop. Try: *"Find me a 3-bed villa in Marbella under €2M."*

## Add to Cursor / Cline

Both clients support remote MCP servers via the same `url` field in their MCP config. Point at `https://heavenhomeshub.com/mcp` — that's it.

## Verify

```bash
curl -sS https://heavenhomeshub.com/mcp \
  -X POST -H 'Content-Type: application/json' \
  --data '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

## About

- **Server**: TypeScript, Firebase Cloud Functions (Node 22, Cloud Run).
- **Maintainer**: [Heaven Homes](https://heavenhomeshub.com) (Bodhisla LTD).
- **Source**: Hosted; this repo is the canonical pointer to the live endpoint and serves as the registry entry. The server code lives in the closed-source Heaven Homes monorepo at `functions/src/seo/mcpServer.ts`.
- **License**: Proprietary (the hosted service is free to call).

## Contact

- Issues with the MCP server: open an issue here.
- General product questions: [heavenhomeshub.com](https://heavenhomeshub.com).
