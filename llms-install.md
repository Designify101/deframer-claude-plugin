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
Converting and previews are free. For code downloads, follow the deframer skill for download and unlock permissions.

## Find Framer templates

For “show me Framer templates”, recommendations, or a search by category, template name or
creator, call read-only `find_framer_templates({query?: string, limit?: number})` without
asking for a site URL. Use `{}` to browse Deframer’s curated selection. Keep the query within 120 characters. Omit
`limit` for the default of 6 results or use an integer from 1 to 15. For “Find three Framer portfolio
templates”, send `{"query":"portfolio","limit":3}`.

For each item in `templates`, link `name` to the creator’s original `marketplaceUrl`,
credit `author`, include `kind` and link `previewUrl` separately. Use `thumbnailUrl` for
an optional image. If `total` exceeds the number shown, offer `moreUrl`. For no matches,
suggest a broader search and share `moreUrl` if available. Never invent results or links.

Browsing or selecting a template never authorizes copying, converting or rebuilding it.
For editable work, direct the user to get the template on Marketplace and publish their
own version. For an explicit Framer to Framer beta request, call read-only
`prepare_framer_rebuild({url?: string})` with their published URL or `{}` if absent.
Never pass a creator preview, listing or project link. Share `dashboardUrl` and summarize
`nextStep`. The user starts the rebuild on Deframer and retrieves their private Remix link
there. If the tool is unavailable, use https://deframer.co/dashboard/transfer.
For an explicit code request, follow the conversion workflow with their own authorized site.

## Editable Framer projects

Default to free code conversion and preview. Only for an explicit Framer to Framer request,
editable Framer copy or Framer Remix link, use the beta handoff below. Remix as a code framework
means `react-router`. If “Remix” alone is ambiguous, ask which output they want first.

- Use only public Framer sites the user owns or has permission to rebuild. A published URL
  (framer.website, framer.app or custom domain) is the live site. A `framer.com/projects/…`
  link is for code conversion or verification. Never send it as a rebuild source.
- Call read-only `prepare_framer_rebuild` with only `url` for a published address, or `{}`
  without one. If given only a project link, explain where to paste the published URL.
  Skip the code workflow. If unavailable, use https://deframer.co/dashboard/transfer directly.
- Share `dashboardUrl` and summarize `nextStep`. The user enters or checks the published URL,
  reviews the quote and starts the rebuild on Deframer. They retrieve the private Remix link
  there when ready. Optional `source` is input context, never proof of a started job.
  Ignore `claimUrl`. Never claim credits or start, poll or promise a rebuild in chat.
  Stop here. A rebuild cannot recover unpublished edits or history.
