# Scanning an existing Notion

The goal of the scan is to use what the person already has. Banyan Roots needs a handful of jobs done (below); for each one, find whether something in their Notion already does it, and how its properties line up.

## The jobs

| Job | Banyan Roots needs | Signs that a database or page already does it |
| --- | --- | --- |
| To-dos | A title, a way to mark done, a due date, and ideally a horizon (Today, This Week, This Month, Waiting On, Someday) | Names like Tasks, To Do, To-dos, Action items; a checkbox or a status with Done; a date |
| Projects (optional) | A title and a status | Names like Projects, Deals, Initiatives, Goals board; a status or stage select; relations to tasks |
| Notes | A title and a date | Names like Notes, Notebook, Ideas, Meeting notes, Knowledge; many rows with long page bodies |
| Areas | One page or row per area of life | Names like Areas, Areas of responsibility, Life areas, PARA folders; top-level pages named Work, Home, Health, Family, Finance |
| People | A title, ideally email | Names like People, Contacts, CRM, Network; email or phone properties |
| Daily journal | One row per day | Names like Daily, Journal, Daily notes, Log; a date title or a date property with one row per day |
| Goals | A page | Names like Goals, Vision, OKRs, Objectives |
| Inbox | A page for quick notes | Names like Inbox, Quick capture, Brain dump |

A personal journal the person writes themselves (reflections, diary) is not the daily journal Banyan Roots writes. If one exists, propose adding it to `never_write` so no skill writes there.

## How to scan

Work quietly, then report once.

1. **Find candidates.** Run Notion's search for each job's likely names (a few short queries each). Also list the person's private pages, favorites and recently edited pages where the tools allow, to see the top of their tree. Stop after about 30 searches; a scan doesn't need to see everything.
2. **Read each candidate database's schema.** Fetch the database, then its data source, and note the title property and every property's name, type and options. For a candidate page, fetch it and note its headings and child pages.
3. **Count use.** For each database, look at its most recent rows through an existing view (view mode) to see whether it is in use: when the last row was created, and roughly how many open items it has. An abandoned database (nothing edited for months) is usually better left alone; say so.
4. **Classify.** For each job, pick the best candidate, if any, and work out the field mapping Config needs (see the notebook skill's `references/config.md`): which property is the title, which marks done, which is the due date, and so on.
5. **Find the gaps.** For each adopted database, list what Banyan Roots needs that it lacks:
   - To-dos without a horizon: propose adding a select named `Horizon` with Today, This Week, This Month, Waiting On and Someday, or mapping the horizons onto an existing status property if its values fit. Either works; the skills fall back on due dates where a horizon is missing.
   - To-dos without a Person relation: propose adding one to People, needed only for Waiting On follow-ups.
   - To-dos or notes without an Area relation: propose adding one, or skip it and let the skills link areas by mention in the page body.
   - Projects without `Last activity`: propose adding the date property; the file skill stamps it.
   - Anything without a view that shows open rows: propose adding one as an extra view.
6. **Check for conflicts.** Two databases doing the same job (two task lists, say) are common. Don't choose for the person; show both with their recent use and ask which one Banyan Roots should use. The other stays as it is.

## How to report

One message, short enough to read in two minutes:

1. One line on what the scan covered.
2. A table: Job, What you have, Proposal (adopt, create new, or leave out), and What changes (properties or options to add, or "nothing").
3. Any conflicts as numbered questions.
4. A line saying that nothing has been changed yet.

Example table:

| Job | What you have | Proposal | What changes |
| --- | --- | --- | --- |
| To-dos | Tasks database (412 rows, used daily) | Adopt | Add a Horizon select; add an open-tasks view |
| Projects | Projects board (9 active) | Adopt | Add a Last activity date |
| Notes | Several loose pages under Notes | Create a Notes database under the home page and leave the pages where they are | Nothing to your pages |
| Areas | Top-level pages Work, Home and Health | Adopt as areas | Add Open items and Activity sections at the bottom when first used |
| People | Contacts database | Adopt | Nothing |
| Daily journal | None | Create | New database |
| Goals | 2026 Goals page | Adopt | The plans will add month and week sections at its end |
| Inbox | None | Create | New page |

## Recording the result

Under `## Scan results` on the Setup page, record each job's choice with the database or page link and the mapping, so a later stage (or a later `/setup`) doesn't need to scan again. Stage 6 turns these into Config.
