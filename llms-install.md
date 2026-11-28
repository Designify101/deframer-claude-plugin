# Installing the Deframer MCP server

Deframer is a remote MCP server. There is nothing to build or run locally, and no API key.

1. Add this server to the MCP settings (Streamable HTTP):

```json
{
  "mcpServers": {
    "deframer": { "type": "streamableHttp", "url": "https://deframer.co/mcp" }
  }
}
```

2. The first call opens an OAuth sign-in on deframer.co (OAuth 2.1 with PKCE and dynamic client
   registration). The user signs in or creates a free account and approves the connection.

3. Test it: call `check_site` with `{"url": "https://example.framer.website"}` (any published Framer
   site address), then `start_conversion` with `{"url": "...", "framework": "next"}` and follow it
   with `get_conversion`.

Frameworks: `next`, `start` (TanStack Start), `astro`, `react-router`, `vite`, `nuxt`, `html`.
Converting and previews are free; the project download is unlocked on deframer.co.
