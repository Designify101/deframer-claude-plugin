---
name: download
disable-model-invocation: true
description: Put a Deframer project into this folder (downloads it when it's unlocked)
argument-hint: "[job-id-or-zip-path] [folder]"
---

Put the user's converted project into the working directory, following the deframer skill
("In Claude Code: put the project in the repository").

1. Which project: $0 if it's a job id or page link; if it's a zip path, skip to step 3. Otherwise
   call `list_conversions` and confirm the conversion with the user.
2. Call `download_project` with the job id.
   - For an unlocked project, share the private download link with its owner. If the user
     asked for local setup, follow the main skill's file checks and use $1 only as a new folder.
   - It isn't unlocked: tell the user the cost and balance from the result, with the unlock link.
     Only with unlock access, sufficient balance and explicit approval of the stated cost,
     retry with `confirm: true`. Use `mode: verified` after verification by project link or tag.
     For `mode: direct`, confirm the direct cost and require explicit ownership or permission
     before adding `permissionConfirmed: true`. Otherwise give the project page.
   - The connection lacks download access: ask the user to run `/mcp` → deframer → Authenticate.
3. For a local ZIP, use the path the user selected. Follow the main skill's local setup
   steps only if requested. Leave existing files intact and explain how to preview the project.
