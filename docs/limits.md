# Limits

What Banyan Roots 1.0 can't do, or does only partly, and why.

## Captures in chat aren't guaranteed

Claude apps don't run anything automatically when a chat conversation ends. Plugin hooks run in Cowork and Claude Code, and chat ignores them. So in chat, a capture happens because the capture skill's description, your profile preference line, or a Claude Project's notebook block tells Claude to write one. It will sometimes be skipped. The evening sweep exists for that case: it reads the day's chats (where Claude's past-chats search is available) and files any that produced work but never captured it.

Chats inside a Claude Project may not be visible to the sweep, which is why setup gives you a notebook block to paste into each Project's instructions.

## Scheduled runs can't ask

The evening routine on a schedule runs with nobody there to answer. It leaves its questions and proposals under "Waiting for" on the Skill Run Log, and you answer them in the next conversation.

## Notion only, for now

Version 1.0 supports Notion. Google Workspace (Docs, Sheets, Drive) and Obsidian are planned. The plugin is built so that only one skill, `notebook`, knows where things are stored, which is what makes adding them possible.

## Notion's plans

- A Free workspace with one owner has no block limit. A Free workspace with two or more owners is capped at 1,000 blocks for its lifetime, after which Notion refuses new content until it is upgraded.
- Some Notion plans limit how often a workspace can run filtered database queries. The skills read databases through saved views to stay under those limits.

## Adopting an existing workspace

Setup adopts databases and pages that already do a job, using their own property names. It adds properties or views only with your yes. It doesn't merge two existing task lists into one, migrate content between databases, or restructure your pages; when you have two databases doing the same job, you choose which one Banyan Roots uses.

## Not in 1.0

- Filing email into the notebook
- Time tracking, invoicing, a sales pipeline or a CRM
- Code activity from GitHub
- Team or shared notebooks (Banyan Roots assumes one person's notebook)

Each of these could be added as an extension (see `extensions.md`).

## Untested on clean accounts

This first version was written from a system its author has used daily, rebuilt to be general. It has not yet been run end to end on a clean account by someone else. Expect rough edges in setup especially, and please report them.
