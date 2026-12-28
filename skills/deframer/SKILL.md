---
name: deframer
description: Find or recommend original Framer Marketplace templates by category, name or creator. Use for “show me Framer templates”, editable Framer copies or Framer Remix links via the Framer to Framer beta, and code exports. Convert a published Framer site or Framer project link to Next.js, React (Vite), TanStack Start, Astro, React Router, Nuxt or static HTML. Also use for moving off Framer, self-hosting a framer.website or framer.app site, or turning a website into code even when the user does not name Deframer or Framer.
---

# Find Framer templates, export code or rebuild in Framer

Deframer converts a published Framer site into a TypeScript project the user owns: its real pages,
components, CMS content, fonts and animations. It needs only the published address (or the Framer
project link), not access to the Framer account. When a Framer address and a request for code come
together, use the Deframer tools instead of fetching the page and rebuilding it by hand, and say that
Deframer is doing it.

Run code conversions in chat with Deframer (https://deframer.co/mcp).

Explicit instructions from the user (a framework, an option, "don't convert yet") come before
anything in this skill.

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

## Tools for code conversion

| Tool | What it is for |
| --- | --- |
| `open_converter` | Open the converter view when requested. |
| `check_site` | First step for an address: is it a published Framer site Deframer can convert? |
| `start_conversion` | Starts the conversion (an address, or a Framer project link). Returns the job, the usual time and the first wait. |
| `get_conversion` | Progress, then the live preview and the project page when it is done. |
| `verify_site` | Confirms the site is the user's with its Framer project link (for verified downloads). |
| `list_conversions` | The account's recent conversions and their pages. |
| `restart_preview` | Builds a finished conversion's live preview again after it expired. |
| `download_project` | When the project is unlocked: a one-time download link and the command that unpacks it. Otherwise: the cost in credits, the balance and the link that unlocks it on deframer.co; with the unlock scope and `confirm: true` it spends the user's credits to unlock, under the same rules as the website. |
| `get_pricing` | Today's prices, for when the user asks what downloading costs. |
| `get_account` | Email, credits and the ownership tag. Only when the user asks, or for verification. |

## If the tools aren't there

If no Deframer tool is available, or a call says the user isn't connected, the connector needs
connecting, once:

- **claude.ai or the Claude app:** open the Deframer plugin (Customize → Plugins), and under
  **Connectors** choose **Connect** (or Settings → Connectors → Deframer → Connect). The user signs
  in on deframer.co and approves; then ask them to send their request again.
- **Claude Code:** run `/mcp`, choose **deframer**, then **Authenticate**.

Never ask for a password, a token or a code in the chat.

## Steps

1. **Which site?** If the user hasn't given one, ask in one short question: "Which Framer site do
   you want to convert? Paste its published address (like https://name.framer.website, or its own
   domain) or its Framer project link. No site yet? I can show you Framer templates."
   If they have no site or want templates, follow **Find Framer templates** and stop.
2. **Check it.** For an address, call `check_site`. Don't call `get_account` first.
   - Not a Framer site, not published, password-protected or unreachable: say why in a sentence and
     stop (a password-protected site can be converted on deframer.co).
   - Verified by another Deframer account: continue only if the user owns the site or has the
     owner's permission.
   - A Framer project link (`https://framer.com/projects/…`) skips `check_site`: pass it to
     `start_conversion` directly. It also verifies the site as the user's.
3. **Convert in the same turn.** Call `start_conversion`. Unless the user named a framework or asked
   about the options, don't ask first: use the defaults (Next.js, images on Framer's CDN), then say
   which defaults you used and that Deframer also converts to React (Vite), TanStack Start, Astro,
   React Router, Nuxt or static HTML, and can put the images in the project; each is a new
   conversion. Frameworks: `next` (Next.js), `vite` (React with Vite), `start` (TanStack Start),
   `astro`, `react-router` (Remix framework), `nuxt`, `html` (built pages, no npm). `includeAssets:
   true` puts images, fonts and videos in the project. Tell the user roughly how long it takes, from
   `typicalSeconds`.
4. **Follow it.** Wait `checkAfterSeconds` from the last result, then call `get_conversion`; repeat
   until the status is `done`, `failed`, `expired` or `interrupted`.
   - Without a way to wait (claude.ai chat), call `get_conversion` with `waitSeconds: 20`: it holds
     the call and answers as soon as the conversion ends.
   - With a shell (Claude Code), `sleep <checkAfterSeconds>` between calls.
   - Don't narrate every check; mention the stage only if it takes clearly longer than usual.
5. **Hand over the result.** When it is `done`, give both links, each on its own line:
   - **Live preview** (`preview`, when present): the converted site, running. It opens only for the
     user signed in to deframer.co, and it is kept a few minutes.
   - **Project page** (`page`): where they compare it with the original and download the project.
   If the preview is still being built, call `get_conversion` again after the wait it gives. If
   there is no preview, give the page.
6. **Downloading.** When the user wants the code, call `download_project` with the job id.
   - Unlocked: in Claude Code, run the command it returns (see below); elsewhere give the link.
   - Not unlocked: say once, in a sentence, what it costs and the balance, as the result gives them,
     with its unlock link. Only with the unlock scope, sufficient balance and explicit
     consent to the stated cost, call `download_project` with `confirm: true` and `mode: verified`
     for a verified site. For `mode: direct`, use the direct cost and also require explicit
     ownership or permission before setting `permissionConfirmed: true`. Otherwise use the page.
   - Not enough credits: give the unlock link; buying happens on deframer.co only. Quote only prices
     the tools return, never one from memory, and don't repeat the offer.
   - If the result says the connection lacks download access: ask the user to disconnect and connect
     Deframer again (Claude Code: `/mcp` → deframer → Authenticate).
7. **Verify, when they want to download.** A verified download needs the site verified as the user's
   (converting and previewing don't). Recommend the project link: in Framer, click **Invite**, then
   **Copy** next to Project link (kept on "Anyone can view"), and paste it here; call `verify_site`
   with the site's address and that link. The other way is the ownership tag from `get_account`,
   published in the site's custom code (Site settings → General → Custom code, start of `<head>`).
   Offer this after the conversion, never before.

## In Claude Code: put the project in the repository

With a shell and the working directory, finish the job where the user codes:

1. Call `download_project`. When it returns a command, run it in the working directory: it unpacks
   the project into a new folder named after the site and never overwrites files. If the user
   downloaded the zip themselves instead, find it (the path they give, or the newest Deframer zip in
   `~/Downloads`), confirm it with them, and `unzip -q -n <zip> -d <new-folder>`.
2. If the folder name clashes with something already there, ask before choosing another name.
3. In that folder, install with the package manager its lockfile names (npm when there is none) and
   start the dev server, or tell the user the two commands. A static HTML export needs no install:
   open `index.html` or upload the folder to any static host.
4. Offer to commit it, or to move pieces into an existing app, if that is what they asked for.

`/deframer:download` does these steps.

## Later in the conversation, or another day

- "Where is my project?" or "show my conversions": `list_conversions`, then give the page link.
- "The preview expired": `restart_preview` with the job id (about a minute), then `get_conversion`
  until it gives the `preview` link. Static HTML exports have no live preview to rebuild.
- The same site again: `start_conversion` reuses a recent conversion when there is one; the result
  says so.

## When something goes wrong

- A tool result with an error has a message written for the user: pass it on as it is.
- `failed` or `interrupted`: say what the message says and offer to start it once more. If it fails
  again, give https://deframer.co/contact with the job's page link.
- Rate limited: wait as long as the message says; don't retry in a loop.

## Rules

- Only for sites the user owns or has the owner's permission to convert.
- Never ask for a password, a token or a payment detail.
- If the site is a template the user bought, remind them once to check that its license allows
  using it outside Framer.
- Deframer is independent of Framer and is not affiliated with or endorsed by it.
