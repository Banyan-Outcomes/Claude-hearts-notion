# Inbox and captures

File every Inbox entry and every unfiled Capture Log row where it belongs, then clear it, so the Inbox stays a holding place and every capture ends up on a page.

## Step 1: Read

1. The Map, and the `file (inbox)` line on the Skill Run Log. That time starts this run's window; if it says `never`, start at the beginning of yesterday.
2. The Inbox page. Everything below its intro paragraph is an entry:
   - **Quick notes** typed or dictated on a phone, usually undated. Dictation errors are common, so read for meaning.
   - **Child pages** created inside the Inbox.
   - **Page-update fallbacks**: `- [ ] YYYY-MM-DD, Chat (topic): ... Likely home: ...` with sub-bullets.
   - **Junk**: empty bullets or test text, which only need removing.
3. The Capture Log's unfiled rows (its unfiled view), oldest first.
4. Loose top-level pages: anything at the top of the person's private pages that was created in the window and belongs in the notebook (a phone note that missed the Inbox). Treat each like an Inbox child page, but only move it when it clearly belongs; otherwise ask.

## Step 2: File each one

1. **Decide what it is and where it goes**, using the Map. One entry can produce several writes:
   - **Something to do**: a To Do row. Title as a clear imperative; horizon from any timing in the note (Today, This Week, This Month or Someday, defaulting to This Week); category by Config's rule; due date if one is given; area, project and person when the note names them.
   - **Something the person is waiting on**: a To Do row at Waiting On, with the person and a follow-up date about a week out unless the note gives one.
   - **News about a project or area**: its page, following the page update's layout (Status, Open items, Decisions, Activity). For a capture, this is usually the whole job: do what the page update would have done in that chat, using the capture's summary and, when the link opens, the chat itself.
   - **A note worth keeping**: a row in Notes, in the person's words, linked to its area and project.
   - **About a person**: their People row's page, under `## Activity`, and their Next Action when the note gives one. A new person gets a row only when the note clearly names someone the person deals with.
   - **A child page or loose page**: move it where it belongs (into Notes, under an area, or into a project's page). Moving keeps its content.
2. **Check for duplicates.** Fetch the destination first. If it already holds the same fact, treat the entry as filed.
3. **Date it honestly.** Use a date the note gives. Otherwise, if the window is one day, use that day; if it spans several, use today and add "(captured between YYYY-MM-DD and YYYY-MM-DD)".
4. **Ask instead of guessing.** When a name matches no one or two people, or the entry could belong in two places, leave it and add a sub-bullet under it: `- file YYYY-MM-DD: <the question>`. For a capture, leave it unfiled and put the question under `## Waiting for <first name>` on the run log. The person answers by editing the note or replying, and the next run files it.
5. **Clear it** once its writes have succeeded. For an Inbox entry, re-fetch the Inbox right before removing it (the person may have added notes meanwhile), then remove only that entry's exact text and sub-bullets with an exact-match update; never replace the whole page, and never touch the intro or entries you didn't file. For a capture, check its Filed box.

## Step 3: Log

1. Queue every page and row created, changed or moved on the Skill Run Log under `- YYYY-MM-DD, file (inbox):`.
2. Set the `file (inbox)` last-run line to the time this run started.

## Example

Inbox note: "call the dentist about jordans appt next week"

1. "Jordan" matches one row in People. There is no Health area page that tracks appointments, so this is a to-do.
2. Add a To Do row: "Call the dentist about Jordan's appointment", horizon This Week, category Family, person Jordan.
3. Re-fetch the Inbox, remove the note, queue the row, and report: "Filed the dentist note as a This Week to-do."
