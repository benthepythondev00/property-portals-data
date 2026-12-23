# Property Portals Data MCP

Hosted Model Context Protocol server with 15 read-only real estate tools across 12 countries. One MCPize key returns live JSON property listing rows from SeLoger (France), Hemnet (Sweden), Zoopla (UK), Daft (Ireland), Fotocasa (Spain), Idealista (Spain, Italy, Portugal), Redfin (US), Rightmove (UK), Trulia (US), Pararius (Netherlands), PropertyGuru (Singapore, Malaysia) and Kleinanzeigen (Germany), plus a stateless Idealista price snapshot and a rent-cut verifier that reads no website.

- Server page and API keys: https://mcpize.com/mcp/property-portals-data
- MCP endpoint: `https://property-portals-data.mcpize.run/mcp` (Streamable HTTP)
- Authentication: `Authorization: Bearer YOUR_MCPIZE_API_KEY`
- Plans: Free 50 calls/month ($0), Pro $9/month for 425 calls, Business $29/month for 1,371 calls.
- Install guide for agents: [llms-install.md](llms-install.md)
- Cline MCP docs: https://docs.cline.bot/mcp/mcp-overview

The server runs its own Apify Actors at call time, so it needs no Apify account, no property portal login, cookie or API key. The server is unofficial and not affiliated with or endorsed by any of the property portals it reads.

## Tools

| Tool | Portal or data | Returns |
|---|---|---|
| `search_seloger_listings` | SeLoger (France) | Sale and rent listings by city-department or search URL: price, price per sqm, rooms, area, energy class, agency, agent name (agency name when no individual contact is published), coordinates and URL |
| `search_hemnet_listings` | Hemnet (Sweden) | Asking price, monthly fee, rooms, living area, address, coordinates, broker and agency |
| `search_zoopla_listings` | Zoopla (UK) | Sale and rent price, beds, baths, address, postcode, agent name and phone, with optional full details (description, EPC, floor area, price history) |
| `search_daft_listings` | Daft.ie (Ireland) | Rent and sale price, bedrooms, property type, BER rating, seller name, coordinates and publish date |
| `search_fotocasa_listings` | Fotocasa (Spain) | Sale and rent price, reduced price, rooms, area, address, coordinates, agency, phone and amenities |
| `search_idealista_listings` | Idealista (Spain, Italy, Portugal) | Price, price per sqm, rooms, area, floor, address, coordinates, agency, agent phone and photos, with price and bedroom filters |
| `search_redfin_listings` | Redfin (US) | For sale, for rent and sold homes: price, beds, baths, sqft, price per sqft, year built, MLS id, coordinates and agent |
| `search_rightmove_listings` | Rightmove (UK) | Sale, rent, new home and commercial listings: price, beds, property type, summary, agent, agent phone, key features, with optional full details and HM Land Registry price history |
| `search_trulia_listings` | Trulia (US) | Sale, rental and sold listings: price, beds, baths, sqft, price per sqft, tags, agent, broker and coordinates |
| `search_rightmove_api_listings` | Rightmove API | Flat JSON rows with price, beds, baths, property type, agent object, photos and change status. Includes a free Manchester rent sample and accepts an optional provider key in `api_key` for live searches |
| `snapshot_idealista_prices` | Idealista snapshot | Stateless rent or sale snapshot: price, area, city, `change_type` snapshot, days on market and listing URL |
| `verify_rent_cuts` | Your own price history | Verdicts for price cuts you supply as JSON or CSV; no website is fetched |
| `search_pararius_rentals` | Pararius (Netherlands) | Rentals with price, address, postcode, rooms, area, interior, letting agent and image |
| `search_propertyguru_listings` | PropertyGuru (Singapore, Malaysia) | Rent and sale price, price per sqft, floor area, bedrooms, district, nearest MRT, station walk minutes and agent |
| `search_kleinanzeigen_api_listings` | Kleinanzeigen API | Flat JSON rows with price, rooms, area, postal code and change status. Includes a free Berlin rent sample and accepts an optional provider key in `api_key` for live searches |

## Connect in Cline

Cline for VS Code, Cursor and Windsurf uses the same MCP settings and remote server flow.

Get a free MCPize key on https://mcpize.com/mcp/property-portals-data first. The Free plan includes 50 calls a month and needs no card. The endpoint requires this key on every request; a request without the Authorization header returns HTTP 401 `Bearer token required`.

### Option 1: Cline CLI

```bash
cline mcp add property-portals-data https://property-portals-data.mcpize.run/mcp --transport http --header "Authorization: Bearer YOUR_MCPIZE_API_KEY" --yes
```

The CLI settings file is `~/.cline/data/settings/cline_mcp_settings.json` (override with `CLINE_MCP_SETTINGS_PATH`). Check the entry with `cline config mcp --json`.

### Option 2: Cline panel (VS Code, Cursor, Windsurf)

1. Open the Cline panel, click the MCP Servers icon, open Configure, then Remote Servers.
2. Server Name: `property-portals-data`
3. Server URL: `https://property-portals-data.mcpize.run/mcp`
4. Transport Type: `Streamable HTTP`
5. Click Add Server, then add the `Authorization: Bearer YOUR_MCPIZE_API_KEY` header in `cline_mcp_settings.json` if the form has no header field.

### Option 3: Cline settings JSON

Add this entry under `mcpServers` in `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "property-portals-data": {
      "type": "streamableHttp",
      "url": "https://property-portals-data.mcpize.run/mcp",
      "headers": {
        "Authorization": "Bearer ${env:MCPIZE_API_KEY}"
      },
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

Set `MCPIZE_API_KEY` in the environment Cline runs in, or replace `${env:MCPIZE_API_KEY}` with your MCPize key. Cline expects `"type": "streamableHttp"` for a remote Streamable HTTP server. A generic `"type": "http"` value is not valid in `cline_mcp_settings.json`, and omitting `type` defaults to legacy SSE.

### Verify the connection

Ask Cline: "List the tools from property-portals-data."

## Example prompts

- "Find flats for sale in Madrid under EUR 600,000 with `search_idealista_listings`, show price per sqm and the agency phone."
- "Compare two-bedroom rents in London from `search_zoopla_listings` and `search_rightmove_listings`."
- "What does a house in Austin, TX cost on `search_redfin_listings` and `search_trulia_listings`?"
- "Check Paris sale prices per sqm in `search_seloger_listings` for the 11th arrondissement."
- "List Amsterdam rentals on `search_pararius_rentals` that allow pets."
- "Check whether a price history row is a real rent cut with `verify_rent_cuts`."
- "Compare Singapore and Johor Bahru condo rents per sqft on `search_propertyguru_listings`."

## Limits

- Every call returns at most 20 rows and accepts at most 5 locations or search URLs.
- Each call runs the source Actor with fixed limits: 180 seconds, 512 MB and a $0.50 upstream charge cap.
- One tool call counts as one call against your MCPize plan, whatever the row count up to the tool's cap.
- The server is stateless. It stores no history between calls, and the Idealista snapshot always returns a full snapshot.
- Values keep each portal's own formats and language. A field a portal does not publish comes back null or omitted, never guessed.
- Upstream failures return a tool error with the HTTP status. Each tool is isolated, so one portal failing never blocks the other 14.
- SeLoger retries DataDome challenges with fresh visitor sessions and returns the listing agency name in `agent_name` when no individual agent is published.
- The two API tools (`search_rightmove_api_listings`, `search_kleinanzeigen_api_listings`) return bundled free samples without a provider key and accept your own provider key in `api_key` for live searches.
- Calls usually finish in 5 to 30 seconds. Set the Cline MCP timeout to at least 240 seconds for the slowest PropertyGuru and SeLoger queries.

## Security and data notes

- All 15 tools are read-only and marked `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true` and `openWorldHint: true`.
- The hosted endpoint runs no local code on your machine. Your MCPize key is sent over HTTPS in the Authorization header and is never stored by the server.
- No portal login, session cookie or source API key is needed. The server runs the portal Actors on its own Apify account.
- The server reads public property portal pages and public APIs. It does not bypass paywalls or log in to portal accounts.
- Data comes from live portals and can change between calls. Rows are snapshots for research and comparison, not a guarantee of availability or price.
- MCPize privacy policy: https://mcpize.com/privacy. MCPize terms: https://mcpize.com/terms.

## FAQ

**Do I need Apify, Idealista, Zoopla or Rightmove accounts?** No. One free MCPize key is enough. The server runs the source Actors on its own Apify account.

**How does billing work?** One tool call counts as one MCPize call. The Free plan includes 50 calls a month. Pro is $9 a month for 425 calls and Business is $29 a month for 1,371 calls. A call returns at most 20 rows.

**Which countries are covered?** France, Sweden, the UK, Ireland, Spain, Italy, Portugal, the United States, the Netherlands, Singapore, Malaysia and Germany.

**Can I paste a portal search URL to keep my filters?** Yes, on the scraper tools that list `search_urls` or `start_urls` (`search_seloger_listings`, `search_hemnet_listings`, `search_zoopla_listings`, `search_fotocasa_listings`, `search_idealista_listings`, `search_rightmove_listings`, `search_trulia_listings`, `snapshot_idealista_prices`, `search_pararius_rentals`, `search_propertyguru_listings`).

**Is the data live?** Yes. Each call runs the source Actor at call time, so prices and listings are read now and can change between calls.

**Does the server keep monitor state between calls?** No. Monitor options are never passed to the Actors. `snapshot_idealista_prices` always returns a full snapshot, and `verify_rent_cuts` works only on the history you supply.

**What happens when a portal blocks a request?** That tool returns a tool error with the HTTP status. The other tools keep working.
