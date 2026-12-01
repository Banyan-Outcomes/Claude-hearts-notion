# Page bodies

Write these with Notion's Markdown (read `notion://docs/notion-flavored-markdown-spec` first for callouts, columns, toggles and mentions). Replace the angle-bracket parts.

## Dashboard (top of the home page)

```
<callout icon="🌱" color="green_bg">
<b>Weekday, YYYY-MM-DD.</b> <mantra, or "Write a mantra on Goals and it will appear here.">
</callout>

### 🎯 This week (<Month D> to <Month D>)
- [ ] (the week plan writes this week's outcomes here)

Full plan: <mention of Goals>

<columns>
<column>
### ✅ Today
- [ ] (the day plan writes today's to-dos here)
</column>
<column>
### 📅 Meetings
(the day plan writes today's meetings and the next 14 days here)
</column>
</columns>

---
```

Below the dashboard, a `## Pages` heading and links (mentions) to Inbox, Notes, Areas, Projects (when it exists), To Do List, People, Goals, Daily Journal, Working with me, System and Archive, plus any adopted pages. The panels are found by their headings (`This week`, `Today`, `Meetings`), so the person can rearrange them freely.

## Inbox

```
Quick notes land here: from your phone, or from Claude when it can't tell where something belongs. Each evening the file skill puts every entry where it belongs and removes it from this page.
```

## Goals

```
<callout icon="🌱" color="green_bg">
<b>Mantra.</b> <one or two sentences, or leave this for later>
</callout>

My goals, from lifelong down to this week. This page is mine; the Banyan Roots plans write only the month and week sections, after I approve them.

## Lifelong
## A few years out
## This year
## This quarter
## This month
(the month plan writes this section)
## This week
(the week plan writes this section)

<details>
<summary>Past plans</summary>
</details>
```

When Goals is an adopted page, don't restructure it. The plan skill adds its month and week sections at the end, and the Past plans toggle below them, the first time it saves.

## Map

```
This page describes how this notebook is laid out and where each kind of information belongs. The Banyan Roots skills read it before they file anything, so when the structure changes, this page changes with it. Config holds the exact links; this page explains them.

## The tree
<the tree as it actually stands, with adopted pages where they really live, one line each saying what it holds>

## Where things go
- A to-do: a row in <To Do List>, with a horizon, a category, and an area or project.
- Something you're waiting on: a to-do with the Waiting On horizon, the person, and a follow-up date.
- A note: a row in <Notes>, linked to its area and project.
- News about a project: its page's Status, Open items, Decisions and Activity.
- News about an area: the area page's Open items and Activity.
- A person: a row in <People>, with notes on their page.
- Anything unclear: the Inbox, with a question.
<adopted pages with special roles, one line each>

## Who writes what
| Writer | Writes |
| --- | --- |
| capture | Capture Log rows during a chat |
| file | Inbox filing, full page updates, and the librarian's tidying, including this Map |
| eod | The evening sweep of captures and chats, missing to-dos, resume notes, the Daily Journal's evening sections, and the dashboard's finished items |
| plan | Month and week sections of Goals after a yes, to-do horizons after a yes, the Daily Journal's Plan section, and the dashboard panels |
| reset | Resume here lines and to-do horizons after a yes |
| wins, context | Nothing; they only read |
| setup, upgrade | Config, this Map, and the structure itself |
| <first name> | Everything else, especially Goals and their own writing |

## Conventions
- Dates are written YYYY-MM-DD.
- To-dos are things you've decided to do and could start now. Steps for a project that isn't active yet stay under Planned work on its page.
- Every Waiting On to-do has a follow-up date; on that date it moves to Today.
- A "Resume here (YYYY-MM-DD)" line under Open items is a bookmark for work left mid-way, not a to-do.
- Items listed under Not to-dos on the Skill Run Log never become to-dos.
- Nothing is deleted; it moves to Archive.
```

## Skill Run Log

```
The Banyan Roots skills keep this page. It records when each one last ran and lists the pages changed since the librarian last reviewed them.

## Last runs
- file (inbox): never
- file (librarian): never
- eod (chats): never

## Changed since the librarian last ran

## Waiting for <first name>

## Not to-dos
Items <first name> has said are not their to-dos. No skill creates to-dos for these.
```

## System

```
Banyan Roots keeps its working pages here: Config, the Map, the Skill Run Log, the Capture Log and the Setup page.
```

## Archive

```
Retired pages and databases. Nothing here is deleted.
```

## An area page (new)

```
<one line: what this area covers for the person>

## Open items

## Activity
```
