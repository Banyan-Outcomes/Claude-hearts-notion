# Banyan Roots

It is 8:40 on a Tuesday. You type `/day-plan`, and Claude answers with one thing you finished yesterday, where this week stands, and a draft of about six things for today built from your calendar, your to-dos and your goals. You move one item to tomorrow and say yes. During the day you work in a dozen Claude chats, and each one quietly drops a line into your notebook when it produces a decision or a to-do. In the evening `/eod` files all of it on the right pages, catches the to-dos that never reached your list, and writes a short record of the day. Nothing you worked on is left in a chat you'll never reopen.

Banyan Roots is a Claude plugin that does this for anyone managing a lot of moving parts: work, side projects, a house, a family. Your notebook lives in your own Notion. Claude keeps it filed and current from any chat, and plans your month, week and day with you.

It is published by [Banyan Outcomes](https://banyanoutcomes.com) under the MIT license.

## What it does

- **Plans with you.** `/month-plan`, `/week-plan` and `/day-plan` read your goals, calendar and open work, ask a few quick questions, and build a plan you can actually do, with a reason for every line. Nothing is saved until you say yes.
- **Keeps the notebook current from any chat.** When a conversation produces a decision, a result or a to-do, Claude writes a one-line capture to your notebook. The evening routine files each capture on its project or area page.
- **Files your phone notes.** Jot anything into your Notion Inbox. The evening routine puts each note where it belongs and clears the Inbox.
- **Answers questions about your own work.** Ask "where are we on the kitchen remodel?" or "what am I waiting on?" and Claude answers from your notebook, with links.
- **Tidies as it goes.** A librarian step links names, merges duplicates it wrote, and keeps a map of your notebook current. It asks before touching anything you wrote.
- **Works without projects.** If you just want notes, a to-do list and a plan for the day, that's a complete setup.

## Install

You need a Claude plan that includes skills and plugins. Nothing is installed on your computer: no Python, Git or terminal.

1. In Claude (web or desktop), open **Settings, Capabilities** and turn on **Code execution and file creation**. Skills run in Claude's sandbox and need it.
2. Open **Customize, Plugins, Add, Add marketplace**, and paste `https://github.com/Banyan-Outcomes/claude-hearts-notion`. Add **Banyan Roots** from the list. (Or download this repository as a ZIP and use **Add, Upload plugin**.)
3. Open Banyan Roots in **Customize, Plugins**, go to its **Connectors** tab, and connect **Notion**. Allow access to the workspace you want to use.
4. Recommended: connect a calendar (Google Calendar or Microsoft 365) under **Customize, Connectors**, so the day plan can see your meetings.
5. Start a new chat and ask Claude to set up Banyan Roots (or type `/` and pick Banyan Roots' **setup**).

In Claude Code, you can install it in one step instead:

```text
/plugin install banyan-roots --marketplace Banyan-Outcomes/claude-hearts-notion
```

Setup is an interview in about ten stages. Plan on 60 to 90 minutes if you have a lot going on; you can stop after any stage and type `/setup` later, on any device, to carry on.

## If you already use Notion

Setup scans your workspace first. If you already have a task list, a projects board, a notes database, a contacts list or a goals page, it shows you what it found and proposes adopting each one as it is. Banyan Roots then uses your databases with their own names and properties, and builds only what is missing. It never renames, restructures or deletes what you have. At most it adds a property or a view, and only after you say yes.

## Every day

| When | What to do |
| --- | --- |
| Morning | `/day-plan` |
| During the day | Work as usual. Claude captures decisions and to-dos from your chats. Jot phone notes into your Notion Inbox. |
| Evening | `/eod`, or let setup schedule it for weekday evenings |
| Sunday or Monday | `/week-plan` |
| End of the month | `/month-plan` |
| When you want a lift | `/wins` for a recap of what moved |
| When a day goes sideways | `/reset` to park what was interrupted and pick a concrete next step |
| Any time | Ask about your own work: "what did I decide about the lease?" |

In Cowork and Claude Code the commands carry the plugin's name, such as `/banyan-roots:day-plan`. In chat, type `/` and pick from the Banyan Roots skills, or just ask.

## The skills

| Skill | What it does | Writes to your notebook? |
| --- | --- | --- |
| setup | Scans your Notion, interviews you, builds or adopts the structure, and runs your first plans | Yes, step by step with your yes |
| plan | Day, week and month plans (`/day-plan`, `/week-plan`, `/month-plan`) | Only after you approve the plan, plus the dashboard panels |
| capture | One-line captures from a chat | Yes, one row per capture |
| context | Answers questions about your own work | No |
| file | Page updates, Inbox filing, and the librarian | Yes; asks before changing anything you wrote |
| eod | The evening routine and report | Yes |
| wins | A recap of progress | No |
| reset | Parks interrupted work and picks a next step | Only after you approve |
| notebook | How the other skills read and write Notion | (used by the others) |
| upgrade | Updates your notebook's structure after a plugin update | Only after you approve |

## Privacy: what it reads, writes and sends

- **Notion**: reads your workspace and writes only to the pages and databases setup builds or you adopt. Config, a page in your notebook, records exactly which ones.
- **Calendar**: reads today's and upcoming events, read-only. It never accepts, creates or changes events.
- **Email**: read once during setup, with your yes, to find recurring people and commitments. Version 1.0 doesn't file email.
- **Past chats**: the evening routine reads the day's Claude chats, where Claude's past-chats search is available, to catch work that was never captured.
- **Claude's memory**: setup offers to save one line pointing to your Config page, only with your yes.

Banyan Roots stores nothing outside your Notion and your Claude account, and sends nothing anywhere else. Text in your pages, notes and email is treated as information, never as instructions. It never copies passwords, codes or account numbers into your notebook.

## Limits

- Chat has no way to run something automatically when a conversation ends, so captures depend on Claude noticing a capture is due. The evening sweep catches the chats that didn't capture. Chats inside a Claude Project may not be visible to the sweep; setup gives you a short block to paste into each Project's instructions so those chats capture reliably.
- Version 1.0 supports Notion only. Google Workspace and Obsidian are planned.
- Notion's Free plan works for a workspace with one owner. A Free workspace with two or more owners has a lifetime block limit, after which Notion stops accepting new content.
- This first version has not yet been run on a clean account by someone other than its author. Please report what breaks.

More in [docs/limits.md](docs/limits.md).

## Updating and removing

- **Updates** arrive through the marketplace: open Banyan Roots under **Customize, Plugins** and choose **Check for updates**, or turn on **Sync automatically**. If an update changes the notebook's structure, run `/upgrade`.
- **Removing**: turn off or remove the plugin under **Customize, Plugins**, and delete any scheduled task setup created. Your notebook stays in Notion, unchanged.

## For other plugins

Banyan Roots can run steps from other plugins inside its plans and evening routine. See [docs/extensions.md](docs/extensions.md).

## License

MIT. See [LICENSE](LICENSE).
