---
name: convert
disable-model-invocation: true
description: Convert a published Framer site into code with Deframer
argument-hint: "<site-url> [next|vite|start|astro|react-router|nuxt|html] [cdn|project]"
---

For an explicit editable Framer copy or Framer Remix link, follow the deframer skill’s
`prepare_framer_rebuild` instructions and stop. Remix framework code uses `react-router`.

Convert the Framer site $0 (its published address, or its Framer project link) with Deframer,
following the deframer skill. If $0 is empty, ask which site, and offer template search.
If they want templates, use `find_framer_templates` as in the deframer skill and stop.
Use $1 as the framework. Default to Next.js when absent and mention the default.
Use $2 for assets. The default cdn option keeps images on Framer’s CDN. The project option
includes the images in the export.

Use the Deframer connector's tools: check_site (not for a project link), then start_conversion,
then get_conversion until it is done, waiting the `checkAfterSeconds` each result gives between
calls. Give the user the live preview link when the result has one, and the project page on
deframer.co, where they compare and download. If it isn't unlocked, say once what the download
costs and the balance if returned, using `download` and its `unlockLink`.
