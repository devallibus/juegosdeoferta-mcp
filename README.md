# Juegos de Oferta — Public Game Prices API & Remote MCP Server

[![mcptry](https://mcptry.com/badge/com.juegosdeoferta/precios)](https://mcptry.com/servers/com.juegosdeoferta/precios)

Public, read-only, zero-auth game price comparison API and stateless remote [Model Context Protocol (MCP)](https://modelcontextprotocol.io) server for **Spain** (`es`, EUR) and **18 Spanish-speaking Latin American markets** (`mx`, `ar`, `bo`, `cl`, `co`, `cr`, `ec`, `sv`, `gt`, `hn`, `ni`, `pa`, `py`, `pe`, `pr`, `do`, `uy`, `ve`).

- **MCP endpoint:** `https://juegosdeoferta.com/mcp` (Streamable HTTP, JSON-only, stateless, no API key)
- **REST API base:** `https://juegosdeoferta.com/api/v1/*`
- **OpenAPI 3.1 spec:** `https://juegosdeoferta.com/openapi.json`
- **Developer docs (ES):** `https://juegosdeoferta.com/desarrolladores` ([Markdown](https://juegosdeoferta.com/desarrolladores.md))

---

## Quick Connect (MCP)

### Claude Code
```bash
claude mcp add --transport http juegosdeoferta https://juegosdeoferta.com/mcp
```

### Cursor (`.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "juegosdeoferta": {
      "url": "https://juegosdeoferta.com/mcp"
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)
```json
{
  "servers": {
    "juegosdeoferta": {
      "type": "http",
      "url": "https://juegosdeoferta.com/mcp"
    }
  }
}
```

### Claude / ChatGPT Custom Connectors
Add a remote MCP connector pointing to:
```
https://juegosdeoferta.com/mcp
```
Authentication: **None** (no OAuth, no API key required).

---

## REST API (`curl` examples)

```bash
# Compare final prices for Hades in Spain (EUR)
curl -s "https://juegosdeoferta.com/api/v1/games/hades/prices?market=es" | jq .

# List top 5 deals in Mexico (MXN)
curl -s "https://juegosdeoferta.com/api/v1/deals?market=mx&limit=5" | jq .

# Read OpenAPI 3.1 schema
curl -s "https://juegosdeoferta.com/openapi.json" | jq .
```

---

## Available MCP Tools (8 read-only tools)

| Tool | Description |
|---|---|
| `search_games` | Search games by title with the best final standard-edition price in one market |
| `get_game_prices` | All offers for a game (slug or title) in one market, ranked strictly by final price |
| `get_price_history` | Historical low in one market or all 19, plus Spain daily price-change points |
| `compare_market_prices` | Cheapest offer and historical low across all 19 markets (charged currency, local currency, EUR) |
| `list_deals` | Active deals below regular price with filters (`platform`, `official_only`, `historical_low`, `max_price`, `genre`, `sort`, `limit`) |
| `list_free_games` | Current and announced giveaways to keep (plus recent when none is active) |
| `get_store_info` | Store tier (`Oficial`, `Autorizado`, `Revendedor`), delivery, activation, fees, refunds, rating |
| `list_markets` | Supported 19 markets with ISO code, currency, locale, and URL |

All 8 tools set `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, and `openWorldHint: false`.

---

## REST API Endpoints

| Endpoint | Description |
|---|---|
| `GET /api/v1/search?q=&market=&limit=` | Search games by title |
| `GET /api/v1/games/{slug}/prices?market=&platform=&edition=` | Offers for a game ordered strictly by final price |
| `GET /api/v1/games/{slug}/history?market=&edition=` | Historical lows (19 markets) + Spain change points |
| `GET /api/v1/games/{slug}/markets` | Best price & historical low across all 19 markets |
| `GET /api/v1/deals?market=&platform=&official_only=&historical_low=&max_price=&genre=&sort=&limit=` | Filtered game deals |
| `GET /api/v1/free` | Current, upcoming, and recent giveaways |
| `GET /api/v1/stores/{store}?market=` | Store trust profile and policies |
| `GET /api/v1/markets` | List of 19 supported markets |

---

## Discovery & Metadata Endpoints

- **Server Card (SEP-2127):** `https://juegosdeoferta.com/mcp/server-card` (alias: `https://juegosdeoferta.com/.well-known/mcp/server-card.json`)
- **AI Catalog:** `https://juegosdeoferta.com/.well-known/ai-catalog.json`
- **OpenAPI 3.1:** `https://juegosdeoferta.com/openapi.json`
- **`llms.txt`:** `https://juegosdeoferta.com/llms.txt`
- **Developer Guide:** `https://juegosdeoferta.com/desarrolladores`

---

## Pricing Transparency, Rate Limits & Privacy

- **Final prices & neutral ranking:** Prices include payment/service fees. Offers are ordered strictly by final price, lowest first. Paid placements (`Patrocinado`) never appear in API or MCP responses and never alter ranking.
- **Buy links (`/go/<offerId>`):** Outbound links redirect to the third-party store and may include an affiliate tag at no extra cost to the buyer.
- **Rate limits:** Cache hits at Bunny CDN are unlimited. Origin cache misses are limited per IP per minute (`120 req/min` on `/api/v1/*`, `300 req/min` on `/mcp`, returning HTTP `429` with `Retry-After`).
- **Privacy:** No account, cookies, or API keys. Search queries and IP addresses are never logged; only aggregate per-tool counters and `/go/` outbound click events are recorded. See [`/legal/privacidad`](https://juegosdeoferta.com/legal/privacidad).

---

## Uso rápido en español

`juegosdeoferta.com` ofrece gratis y sin registro el comparador de precios de videojuegos para España y 18 países de Latinoamérica tanto por **API REST** (`/api/v1/*`) como mediante **servidor MCP remoto sin estado** (`https://juegosdeoferta.com/mcp`):

- **Precios finales:** incluyen comisiones, moneda de cobro e importe aproximado en moneda local, ordenados exclusivamente por precio final.
- **Conecta en un paso:** añade `https://juegosdeoferta.com/mcp` en Claude Code (`claude mcp add --transport http juegosdeoferta https://juegosdeoferta.com/mcp`), Cursor, VS Code o conectores de Claude/ChatGPT.
- **Documentación completa:** [juegosdeoferta.com/desarrolladores](https://juegosdeoferta.com/desarrolladores) ([versión Markdown](https://juegosdeoferta.com/desarrolladores.md)).
