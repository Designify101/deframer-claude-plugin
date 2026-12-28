---
name: rebuild
description: Open the Framer to Framer beta for an editable copy of a published site
argument-hint: "[published-url]"
---

Follow the deframer skill for an editable Framer project. Use $0 only if it is a published URL.

For an explicit request to rebuild without a URL, call the tool with `{}`.
For template recommendations, use `find_framer_templates` instead.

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
