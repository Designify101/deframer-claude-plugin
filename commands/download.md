---
description: Put a Deframer project into this folder (downloads it when it's unlocked)
argument-hint: "[job-id-or-zip-path] [folder]"
---

Put the user's converted project into the working directory, following the deframer skill
("In Claude Code: put the project in the repository").

1. Which project: $0 if it's a job id or page link; if it's a zip path, skip to step 3. Otherwise
   call `list_conversions` and confirm the conversion with the user.
2. Call `download_project` with the job id.
   - It returns a command: run it in the working directory (it unpacks into a new folder and never
     overwrites files). Rename the folder to $1 afterwards if given.
   - It isn't unlocked: tell the user the cost and balance from the result, with the unlock link.
     Only with unlock access, sufficient balance and explicit approval of the stated cost,
     retry with `confirm: true`. Use `mode: verified` after verification by project link or tag.
     For `mode: direct`, confirm the direct cost and require explicit ownership or permission
     before adding `permissionConfirmed: true`. Otherwise give the project page.
   - The connection lacks download access: ask the user to run `/mcp` → deframer → Authenticate.
3. A zip the user downloaded: confirm the file, then `unzip -q -n <zip> -d <folder>`.
4. Install with the package manager its lockfile names (npm when there is none) and start the dev
   server, or tell the user the two commands. For a static HTML export there is nothing to install:
   open `index.html` or upload the folder to any static host.
