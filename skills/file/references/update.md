# Page update

Record this conversation's work on the page it belongs to: rewrite Status and Open items, add Decisions, add one dated Activity line, and stamp Last activity, so the plans and the evening routine can see what moved.

If nothing has changed since the last update in this conversation (no new decision, result, status change or open item), say "Nothing new for the notebook" and stop.

## Step 1: Find the page

Stop at the first that gives a confident match:

1. **A pointer in the conversation**: a Claude Project's instructions or a repository's CLAUDE.md may name the page (a `## Notebook` block). If the conversation worked on something else, follow the work, not the pointer.
2. **Already in context**: a page this conversation already fetched or updated.
3. **Search** by the project, area or person name the conversation used. Accept a result only when it is a row in Projects, Areas or People (or an area page Config lists) and its title clearly names the same thing.
4. **The Inbox**, when two candidates fit equally or nothing fits (Step 5). Never create a project or area just to have somewhere to write.

One conversation can touch up to three pages (two projects, say). Update each; beyond three, update the main one and mention the rest there.

## Step 2: Decide what changed

Since the last update (or the start of the conversation):

- **Status**: where it stands now, in two or three sentences.
- **Open items**: new ones, finished ones, ones that no longer apply.
- **Decisions**: what was decided, and why if a reason was given.
- **Worth keeping**: a scope, key numbers, links to files and drafts.
- **To-dos and waiting items**: things the person committed to or is waiting on.

Leave out how the conversation got there.

## Step 3: Write the page

Fetch the page. Edit only the sections below and dated notes you add.

- **Project page**: `## Status`, `## Open items` and `## Decisions` at the top in that order (create any that are missing at the start of the page), notes in the middle, `## Activity` at the bottom.
- **Area page**: `## Open items` and `## Activity` at the bottom.

How to edit each:

- **Status**: replace the text under it.
- **Open items**: add new items as `- [ ] item`; check off finished ones; don't delete items.
- **Resume here**: if the work stopped mid-way, add or replace one bullet `- Resume here (YYYY-MM-DD): where it stands; the next concrete action.`
- **Decisions**: append `- YYYY-MM-DD: the decision, and the reason`.
- **Notes**: substantial content goes in a new `## YYYY-MM-DD: Topic` section just above Activity, kept short, linking to files rather than pasting them.
- **Activity**: one line, `- YYYY-MM-DD, Chat (short topic): what happened and the result.` If the last line already has today's date and the same source and topic, replace it.

## Step 4: To-dos and properties

- New to-dos and waiting items become To Do rows by the notebook's conventions, linked to the project or area and to the person when someone is named.
- On a Projects row, set Last activity to today, and Next Milestone and Due when the conversation set them.

## Step 5: The Inbox fallback

When no page fits, append to the Inbox:

```
- [ ] YYYY-MM-DD, Chat (short topic): one-line summary. Likely home: best guess, or "unclear".
	- status, decisions and open items as sub-bullets
```

The Inbox step files it later.

## Step 6: Log and report

Queue the pages changed on the Skill Run Log (`- YYYY-MM-DD, file (update):` and mentions). Report in one or two lines with links. If there are unfiled captures from this same conversation, mark them filed, since this update covers them.
