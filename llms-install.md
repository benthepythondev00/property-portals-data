# Install Property Portals Data MCP in Cline

Property Portals Data MCP is a hosted remote MCP server with 15 read-only real estate tools across 12 countries. It returns live JSON property listing rows from SeLoger, Hemnet, Zoopla, Daft, Fotocasa, Idealista, Redfin, Rightmove, Trulia, Pararius, PropertyGuru and Kleinanzeigen, plus a stateless Idealista price snapshot and a rent-cut verifier. It runs on our own Apify Actors, so Cline needs no portal account, cookie or source API key.

- Server page and API key: https://mcpize.com/mcp/property-portals-data
- Repository: https://github.com/benthepythondev00/property-portals-data
- Endpoint: `https://property-portals-data.mcpize.run/mcp` (Streamable HTTP)
- Authentication: `Authorization: Bearer YOUR_MCPIZE_API_KEY`
- Plans on MCPize: Free 50 calls/month, Pro $9/month for 425 calls, Business $29/month for 1,371 calls.

## 1. Get a free MCPize key

Open https://mcpize.com/mcp/property-portals-data and create a free MCPize key. Every tool call counts as one MCPize call. The Free plan includes 50 calls a month and needs no card.

The endpoint requires this key on every request. A request without the Authorization header returns HTTP 401 with message `Bearer token required`.

If the user already gave you a key, use it. Otherwise ask the user for their `MCPIZE_API_KEY` or put the placeholder `YOUR_MCPIZE_API_KEY` in the config and tell the user to replace it before the first tool call.

## 2. Add the server to Cline

Cline reads this file and `README.md`. Use one method. Cline for VS Code, Cursor and Windsurf uses the same MCP settings.

### Option A: Cline CLI

```bash
cline mcp add property-portals-data https://property-portals-data.mcpize.run/mcp --transport http --header "Authorization: Bearer YOUR_MCPIZE_API_KEY" --yes
```

Check the saved entry:

```bash
cline config mcp --json
```

The CLI settings file is `~/.cline/data/settings/cline_mcp_settings.json` (override with `CLINE_MCP_SETTINGS_PATH`).

### Option B: Cline settings JSON

Open the Cline panel, click the MCP Servers icon, open Configure, and click Configure MCP Servers. Add this entry under `mcpServers` in `cline_mcp_settings.json`:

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

### Option C: Cline Remote Servers tab

Open the Cline panel, click the MCP Servers icon, open Configure, then Remote Servers. Use Server Name `property-portals-data`, Server URL `https://property-portals-data.mcpize.run/mcp` and Transport Type `Streamable HTTP`. Click Add Server, then add the `Authorization: Bearer YOUR_MCPIZE_API_KEY` header in `cline_mcp_settings.json` if the form has no header field.

## 3. Verify the connection

After adding the server, run `cline config mcp --json` and confirm `property-portals-data` is listed with `streamableHttp`. Then ask Cline:

"List the tools from property-portals-data."

You should see 15 tools, all read-only.

## 4. Call the tools

The 15 read-only tools: `search_seloger_listings`, `search_hemnet_listings`, `search_zoopla_listings`, `search_daft_listings`, `search_fotocasa_listings`, `search_idealista_listings`, `search_redfin_listings`, `search_rightmove_listings`, `search_trulia_listings`, `search_rightmove_api_listings`, `snapshot_idealista_prices`, `verify_rent_cuts`, `search_pararius_rentals`, `search_propertyguru_listings`, `search_kleinanzeigen_api_listings`.

Example arguments:

- `search_idealista_listings` `{"locations":["madrid"],"operation":"sale","max_price":600000,"limit":5}` returns Idealista sale rows in Madrid with price, area, price per sqm, agency and URL.
- `search_zoopla_listings` `{"locations":["London"],"channel":"RENT","limit":5}` returns Zoopla rental rows with price, bedrooms, address, agent and phone.
- `search_rightmove_listings` `{"locations":["Leeds"],"channel":"BUY","limit":5}` returns Rightmove sale rows with price, beds, agent and summary.
- `search_redfin_listings` `{"location":"Austin, TX","listing_type":"for_sale","limit":5}` returns Redfin rows with price, beds, baths, sqft and coordinates.
- `search_seloger_listings` `{"locations":["lyon-69"],"operation":"rent","limit":5}` returns SeLoger rows with price, rooms, area, energy class, agency and agent name.
- `verify_rent_cuts` `{"history":[{"listing_id":"a1","price":1800,"observed_at":"2026-10-01"},{"listing_id":"a1","price":1650,"observed_at":"2026-12-01"}]}` returns a rent-cut verdict without fetching any website.

## Limits and billing

- Every call returns at most 20 rows and takes at most 5 locations or search URLs. Each call runs the source Actor with fixed limits: 180 seconds, 512 MB and a $0.50 upstream charge cap.
- One tool call counts as one call on the MCPize plan: Free 50 calls/month, Pro $9 for 425 calls, Business $29 for 1,371 calls.
- The server is stateless. Monitor options are never passed to the Actors, and `snapshot_idealista_prices` always returns a full snapshot.
- The two API tools (`search_rightmove_api_listings`, `search_kleinanzeigen_api_listings`) return bundled free samples without a provider key and accept your own provider key in `api_key` for live searches.
- Upstream failures return a tool error with the HTTP status. Each tool is isolated, so one portal failing never blocks the other 14.
- Slowest calls (PropertyGuru, SeLoger) can take up to 180 seconds. Set the Cline MCP timeout to at least 240 seconds.

## Safety and data notes

- All 15 tools are read-only and marked `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true` and `openWorldHint: true`.
- The hosted server runs no local code on the user's machine and stores no data between calls. The MCPize key is sent over HTTPS in the Authorization header.
- No source account, login or cookie is needed; the server runs the portal Actors on its own Apify account.
- The server reads public property portal pages and public APIs, and is not affiliated with or endorsed by any of the portals.

Server page and API key: https://mcpize.com/mcp/property-portals-data. Privacy policy: https://mcpize.com/privacy. Terms: https://mcpize.com/terms.
