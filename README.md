# Deframer for Claude

Give Claude the address of a Framer site you own, and Deframer makes one of two things from it:

- **A new Framer project you can edit.** You get a Remix link that opens a copy in your own Framer workspace, and usually a live copy to compare with the original.
- **A code project you own**, in Next.js, TanStack Start, Astro, React Router, React with Vite, Nuxt or static HTML, with a running preview.

Both start from the published address. You never share your Framer account.

## Try it

- "What can I do with my Framer site? It's at example.framer.website"
- "Remix my published site into my Framer workspace"
- "How is my rebuild going?"
- "Convert my Framer site to Astro and put the images in the project"
- "I want to host my Framer site myself. Give me the code."
- "Convert my Framer site to code, then rebuild it as a new Framer project"
- "Show me Framer templates for a photography portfolio"

## Rebuild a site in Framer

1. Claude checks the address and tells you how many pages the site has, how many credits a rebuild uses and how long it usually takes. Nothing starts yet.
2. You confirm that the site is yours, or that you may rebuild it, and say yes to that number of credits.
3. Deframer reads the published site, rebuilds it in Framer and compares the pages. You can leave the chat meanwhile: Deframer emails you when it is finished.
4. Claude gives you the Remix link, the live copy if there is one, and every point you should check by hand before you publish.

If a rebuild fails, its credits come back. A rebuild contains what is published. Unpublished edits and the history of the old project are not in it. The live copy is public and only for looking at.

## Export a site to code

Claude checks the site, converts it and gives you a live preview and the project page, where you compare it with the original. It starts with Next.js and keeps images on Framer's CDN unless you ask for another framework or for the images in the project. A Framer project link (in Framer: **Invite**, then **Copy** next to Project link) works here too and also proves that the site is yours.

For the files, ask for the download. Claude gives you a private link that works once within five minutes, and you save the ZIP where you like.

When your project is there, Claude may ask you, once, whether you would also like the same site as a new Framer project. Nothing happens unless you say yes. Then it checks the site and tells you the number of credits before anything starts.

## Find Framer templates

Claude searches a selection of Framer Marketplace templates by kind, name or creator and links the creator's own listing and preview. The listing gives you the template as a Framer project. Looking at templates starts nothing.

## Credits and payment

Converting and previewing are free. A rebuild and a code download use credits of your Deframer account, unless your plan covers them. Claude names the exact number and asks before it uses any. Credits come with a plan, which you choose on https://deframer.co/pricing. Nothing is bought in the chat.

## Install

**Claude on the web, desktop and mobile:** open Customize, then Plugins, and add Deframer. If it isn't listed there, choose **Add**, then **Add marketplace**, enter `Designify101/deframer-claude-plugin` and add Deframer from it. On its page choose **Connect** under Connectors. Sign in on deframer.co, or create an account there, and approve. Then ask Claude in any chat.

**Claude Code:**

```
/plugin install deframer --marketplace Designify101/deframer-claude-plugin
```

On versions before 2.1.275, run `/plugin marketplace add Designify101/deframer-claude-plugin` and then `/plugin install deframer@deframer`.

The first time, run `/mcp`, choose **deframer** and then **Authenticate**. If it isn't in that list, run `/reload-plugins --force` or start a new session. After that just ask, or start a skill yourself:

- `/deframer:deframer` helps you choose.
- `/deframer:rebuild [address]` rebuilds a site in Framer.
- `/deframer:convert [address or project link] [framework] [cdn or project]` exports a site to code.
- `/deframer:download [conversion]` gets the files of a finished conversion.
- `/deframer:templates [words]` finds templates.

**Connected before rebuilds existed?** The first time you start one, Claude asks you to allow Deframer again. In Claude Code, use `/mcp`, **deframer**, **Authenticate**.

## Other agents

The same repository works in many agents, because it follows the open [Agent Plugins](https://agent-plugins.org) format (`plugin.json`, `skills/`, `mcp.json`). Each one connects to the same remote MCP server, `https://deframer.co/mcp` (Streamable HTTP, sign-in with OAuth on deframer.co, no API key).

**Cursor:** add the server to `~/.cursor/mcp.json`, or to `.cursor/mcp.json` in one project. Then open Customize, sign in to deframer under MCPs, and ask the agent. `npx skills add Designify101/deframer-claude-plugin` adds the skills too.

```json
{
  "mcpServers": {
    "deframer": { "url": "https://deframer.co/mcp" }
  }
}
```

The others:

- **Codex:** `codex plugin marketplace add Designify101/deframer-claude-plugin`, then `codex plugin add deframer@deframer` and `codex mcp login deframer`.
- **VS Code:** run **Chat: Install Plugin from Source** and enter `https://github.com/Designify101/deframer-claude-plugin`.
- **GitHub Copilot CLI:** `copilot plugin marketplace add Designify101/deframer-claude-plugin`, then `copilot plugin install deframer@deframer`.
- **Kiro:** in the powers panel choose **Add Custom Power**, then **Import power from a repository URL**, and enter the repository's address.
- **Google Antigravity:** `agy plugin install https://github.com/Designify101/deframer-claude-plugin`
- **Devin:** `devin plugins install Designify101/deframer-claude-plugin`
- **Perplexity Computer:** under Plugins choose **Add custom**, then **Import plugin from GitHub**, and enter the repository's address.
- **Gemini, Amp, OpenCode and other agents with skills:** `npx skills add Designify101/deframer-claude-plugin`, then add the MCP server.
- **Other apps that take a remote MCP server:** add `https://deframer.co/mcp`. Windsurf, Zed, JetBrains, Mistral, Replit, Lovable, Notion, Linear, Dust and Grok can sign in, and so can every app on your own computer. Steps for many of them: https://deframer.co/docs
- **MCP registry:** `co.deframer/deframer` (`server.json`).

## What the connection may do

| Permission | What it allows | Tools |
| --- | --- | --- |
| Account | See your email address, credits and ownership tag | `get_account` |
| Convert | Check sites, convert them, follow conversions and rebuilds | `check_site`, `start_conversion`, `get_conversion`, `list_conversions`, `restart_preview`, `verify_site`, `check_framer_rebuild`, `get_framer_rebuild`, `list_framer_rebuilds` |
| Download | Get the private link to a project whose download is open | `download_project` |
| Use credits | Open a download or start a rebuild with credits you already have, each time after your yes | `download_project`, `start_framer_rebuild` |

`find_framer_templates`, `open_converter`, `prepare_framer_rebuild` (opens the review page on deframer.co) and `get_pricing` need nothing beyond the connection.

You can disconnect any time in your dashboard under Connected apps.

## If something is missing

- **Claude says it can't use Deframer:** the connector may be off in this chat. Turn it on under **+** in the message box.
- **Claude knows the tools but not these workflows:** skills need **Code execution and file creation**, in Claude's Settings under Capabilities. Without them the connector still works.
- **"Allow Deframer again":** the connection is older than what you asked for. Allow it, and Claude goes on. Nothing was started or charged.

## Privacy and support

The plugin is a set of instructions and the address of Deframer's server. It runs no code on your computer. Claude sends deframer.co only what a request needs: the site address or Framer project link you give, your choices and the words of a template search. It doesn't send your conversation or your files. Keep passwords and tokens out of the chat.

Privacy: https://deframer.co/privacy · Terms: https://deframer.co/terms · Help, and reports of a security problem: https://deframer.co/contact

Use it only for sites you own or have the owner's permission to rebuild or convert. Deframer is independent of Framer and is not authorized by, endorsed by, sponsored by or affiliated with Framer. Framer is a trademark of its owner.
