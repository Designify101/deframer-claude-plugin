# Deframer for Claude

Turn a published Framer site you own into a TypeScript project from a conversation with Claude. Ask
"convert my Framer site to Next.js" (or "help me move off Framer") and Claude checks the site,
converts it with Deframer (deframer.co) and follows the conversion, then gives you a live preview
and the project page, where you compare it with the original and download it. In Claude Code,
Claude then unzips the project into your repository and starts it.

Frameworks: Next.js, React (Vite), TanStack Start, Astro, React Router and Nuxt, or Static HTML
(the built pages, ready to upload). Assets can stay on Framer's CDN or be downloaded into the
project.

## Find Framer templates

Ask “Show me Framer templates” or “Find Framer templates for a photography portfolio.”
`find_framer_templates` searches by category, name or creator and returns original Framer
Marketplace listings with creator names and previews. Choosing a result starts no job.
For an editable project, get the template through the creator’s listing, publish your own
version and use its published address for the beta.

## Framer to Framer beta

For an editable copy, ask “Help me rebuild my published site in Framer.” The read-only
`prepare_framer_rebuild` tool opens the path to [Deframer](https://deframer.co/dashboard/transfer).
Use that page directly if the tool is unavailable. Paste the published site URL there, review
the quote and start the rebuild yourself. The private Remix link appears in your dashboard.
Chat cannot claim credits or start a rebuild. No additional OAuth scope is required.

A Framer project link from **Invite → Copy project link** works for code conversion and
verification. Rebuilds need the public site address and only reflect published content.
Use sites you own or have permission to rebuild.

## Install

**claude.ai and the Claude app:** add Deframer from the directory (Customize → Plugins), then open
it and choose **Connect** under **Connectors**: you sign in on deframer.co and approve the
connection. Then ask Claude in any chat.

**Claude Code:**

```
/plugin marketplace add Designify101/deframer-claude-plugin
/plugin install deframer@deframer
```

The plugin adds Deframer's MCP server (`https://deframer.co/mcp`). The first time you use it, run
`/mcp`, choose **deframer** and **Authenticate**. Then ask Claude, or use the commands:

- `/deframer:templates [query]` browses templates, for example `/deframer:templates portfolio`.
- `/deframer:convert <site-url> [next|vite|start|astro|react-router|nuxt|html] [cdn|project]`
- `/deframer:rebuild [published-url]` gives you the dashboard link.
- `/deframer:download [job-id-or-zip-path] [folder]` unpacks an available code project into
  a new folder and starts it.

## Other agents

The same repository works as a plugin in several agents. Every one connects to the same remote MCP
server, `https://deframer.co/mcp` (Streamable HTTP, OAuth sign-in on deframer.co, no API key).

- **Cursor**: install Deframer from the Cursor Marketplace, or add the server in Settings → MCP
  (`.cursor-plugin/plugin.json`, `mcp.json`).
- **Google Antigravity**: `agy plugin install` from this repository (`.antigravity-plugin/plugin.json`,
  `mcp_config.json`).
- **Any agent with skills** (Claude Code, Codex, Cursor, Gemini, Amp, OpenCode and others):
  `npx skills add Designify101/deframer-claude-plugin`, then connect the MCP server.
- **VS Code, Windsurf, Zed, JetBrains, Kiro, Gemini, Manus, Perplexity**: add
  `https://deframer.co/mcp` as a remote MCP server. Setup guides: https://deframer.co/docs
- **MCP registry**: listed as `co.deframer/deframer` in the official MCP registry (`server.json`).

Tools: `find_framer_templates`, `prepare_framer_rebuild`, `download_project`, `open_converter`, `check_site`, `start_conversion`, `get_conversion`, `list_conversions`, `restart_preview`,
`verify_site`, `get_account`, `get_pricing`.

## Credits and payment

Converting and previewing are free. Buy credits only on deframer.co. With `download` access,
the connector can fetch a one-use link for an open code download. With `unlock` access it
can spend existing credits for a code download after you approve the stated cost. Verified
downloads use the project link or ownership tag. Direct downloads require permission. Disconnect it any time under Dashboard → Connected apps.

## Privacy

The plugin sends deframer.co the template searches, URLs and project links you provide for these workflows. Sign-in is OAuth: no password or token
goes through the chat, and the plugin stores nothing itself.
Privacy policy: https://deframer.co/privacy · Terms: https://deframer.co/terms · Support:
https://deframer.co/contact

Only for sites you own or have the owner's permission to convert. Deframer is independent of Framer
and is not authorized by, endorsed by, sponsored by or affiliated with Framer. Framer is a trademark
of its owner.
