# The librarian

Over time a notebook collects the same fact in two places, names typed as plain text instead of links, pages in the wrong place and sections out of order. The librarian reviews everything that changed since it last ran and tidies it, so the person (or Claude) can open any page, understand it, and follow its links.

## What it changes on its own, and what needs a yes

**Do without asking.** These are reversible and touch only structure or skill-written text:

- Turn plain-text names of people, projects, areas and other pages into mentions.
- Fill a missing relation when the match is unambiguous: a to-do's person, area or project when its text or source page names them; a note's area or project.
- In skill-written sections (Status, Open items, Decisions, Activity, and dated lines starting with Chat, Cowork, Code or Capture), merge duplicate lines, put Activity lines in date order (oldest first), write dates as YYYY-MM-DD, and add a missing section the layout calls for.
- Move a clear stray (a skill-written note that landed on the wrong page) to where the Map says it belongs.
- Keep the Map current (below).

**Ask first.** List these as numbered proposals and act only on a yes:

- Any change to text the person wrote: rewording, moving, merging or removing it.
- Merging two pages or rows, or archiving either.
- Renaming a page the person created.
- Moving a page that is not a clear stray.
- Changing database properties, views, or the shape of the tree.

**Never** write in Goals or `never_write` pages, never delete, and never remove the tags that embed child pages and databases in a page.

## Step 1: Read

1. The Map, and the Skill Run Log: the `file (librarian)` line starts the window (the past seven days if it says `never`), and any proposals under `## Waiting for <first name>` come first in Step 4.

## Step 2: Find what changed

Build one list, without duplicates:

1. **The queue**: every page mentioned under `## Changed since the librarian last ran`.
2. **New pages**: search for pages created in the window under the home page, where search supports a date filter; otherwise the recently edited pages the tools can list.
3. **Projects** whose Last activity falls in the window.

Leave out the Skill Run Log, the Map (Step 5), Goals, Config, Daily Journal rows, `never_write` pages and the person's archived pages. If the list holds more than about 60 pages, review the 60 most recently edited and leave the rest queued for next time.

## Step 3: Review each page

- **Redundancy**: the same fact in two places (the same to-do as two rows, the same meeting logged twice, an Inbox note filed twice). The copy that belongs where the Map says stays; anywhere else it becomes a link. A project page may repeat a Waiting On item as an open item; that pair is not a duplicate.
- **Links**: names should be mentions, and relations should be set where the page names the related row.
- **Placement**: the page sits where the Map says its kind of content belongs.
- **Layout**: project pages follow the section order; area pages carry Open items and Activity at the end.
- **Readability**: titles name their subject; no empty sections, leftover template text or empty bullets. An empty page created in the window goes on the proposal list, not into Archive.

Make the changes the first list allows and collect the rest as proposals.

## Step 4: Ask about the rest

List proposals as a numbered list, starting with any carried over, each with a link and one line on what you'd change and why. Carry out the ones the person approves. Write any they don't answer (or all of them, in a scheduled run) under `## Waiting for <first name>` on the run log, replacing older proposals about the same page.

## Step 5: Keep the Map current

Edit the Map so it describes the notebook as it now stands: add a new structural page or database the person created, update anything moved, renamed or archived, and refresh the property lists of the databases Config names when their schema has changed (a property added in a chat changes no page and would otherwise go unnoticed). If a database or page Config points to has moved or been renamed, update Config too and say so in the report. Make no other Map edits.

## Step 6: Log

Clear the queue lines this run covered, and set the `file (librarian)` last-run line to the time this run started.
