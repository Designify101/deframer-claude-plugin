# Deframer for Claude

Give Claude the address of a Framer site you own, and Deframer makes one of two things from it:

- **A new Framer project you can edit.** You get a Remix link that opens a copy in your own Framer workspace, and usually a live copy to compare with the original.
- **A code project you own**, in Next.js, TanStack Start, Astro, React Router, React with Vite, Nuxt or static HTML, with a running preview.

Both start from the published address. You never share your Framer account.

## Try it

- "What can I do with my Framer site?" with its address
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

Claude checks the site, converts it and gives you a live preview and the project page, where you compare it with the original. It starts with Next.js and keeps images on Framer's CDN unless you ask for another framework or for the images in the project. A Framer project link works here too and also proves that the site is yours. Check the license of a template you bought before you use it outside Framer.

For the files, ask for the download. Claude gives you a private link that works once within five minutes, and you save the ZIP where you like.

When your project is there, Claude may ask you, once, whether you would also like the same site as a new Framer project. Nothing happens unless you say yes. Then it checks the site and tells you the number of credits before anything starts.

## Find Framer templates

Claude searches a selection of Framer Marketplace templates by kind, name or creator and links the creator's own listing and preview. Looking at templates starts nothing.

## Credits and payment

Converting and previewing are free. A rebuild and a code download use credits of your Deframer account, unless your plan covers them. Claude names the exact number and asks before it uses any. Credits come with a plan, which you choose on Deframer's website. Nothing is bought in the chat.

## Connect it

After you add the plugin, choose Connect under Connectors on its page. Sign in on Deframer's website, or create an account there, and approve. In Claude Code, type /mcp, choose deframer and then Authenticate. If you connected Deframer before it could rebuild sites here, Claude asks you to allow it again when you start the first one.

## If something is missing

- Claude says it can't use Deframer: the connector may be off in this chat. Turn it on under the plus sign in the message box.
- Claude knows the tools but not these workflows: skills need Code execution and file creation, in Claude's Settings under Capabilities. Without them the connector still works.

## What it sends

The plugin is a set of instructions and the address of Deframer's server. It runs no code on your computer. Claude sends Deframer only what a request needs: the site address or Framer project link you give, your choices and the words of a template search. It doesn't send your conversation or your files. Keep passwords, tokens and payment details out of the chat.

You can disconnect any time in your Deframer dashboard under Connected apps.

Deframer is independent of Framer and Anthropic. Framer is a trademark of its owner.
