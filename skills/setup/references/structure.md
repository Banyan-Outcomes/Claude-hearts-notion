# What setup creates when nothing exists

These are the defaults for anything the person doesn't already have. Adopted databases and pages keep their own names; Config records the names actually in use. Create pages top-down (a parent before its children), databases with all their properties, relations after both ends exist, and views last. After creating each thing, fetch it once to record its URL, data source and view URLs for Config.

## The tree

```
<home page, default "Organizer">     dashboard at the top, links below
├── Inbox                            quick notes from the phone; filed each evening
├── Notes                            database: one row per note
├── Areas                            database: one row per area of life
├── Projects                         database: one row per project (only if the person has projects)
├── To Do List                       database: every to-do and everything being waited on
├── People                           database: contacts and follow-ups
├── Goals                            the person's own goals, lifelong down to this week
├── Daily Journal                    database: one row per day, plan and what happened
├── Working with me                  how Claude plans with the person
├── System
│   ├── Banyan Roots Config          where everything is (the notebook skill reads it)
│   ├── Map                          the human-readable description of the notebook
│   ├── Skill Run Log                last runs, the librarian's queue, Not to-dos
│   ├── Capture Log                  database: captures from chats, filed each evening
│   └── Banyan Roots Setup           setup's progress
└── Archive                          retired pages; nothing is deleted
```

## Databases

### To Do List

| Property | Type | Notes |
| --- | --- | --- |
| Task | title | a clear imperative |
| Horizon | select: Today, This Week, This Month, Waiting On, Someday | |
| Done | checkbox | open rows are unchecked |
| Due | date | for Waiting On, the day to follow up |
| Category | select: the categories from the interview | |
| Area | relation → Areas (To Dos) | |
| Project | relation → Projects (To Dos) | only with a Projects database |
| Person | relation → People (To Dos) | |

Views: **Open** (table, Done is unchecked, sort Due ascending), used by the skills. Also useful to the person: **Today** (Horizon is Today), **Waiting On** (Horizon is Waiting On, grouped by Person).

### Notes

| Property | Type |
| --- | --- |
| Name | title |
| Date | date |
| Area | relation → Areas (Notes) |
| Project | relation → Projects (Notes), only with a Projects database |
| Tags | multi-select (empty to start) |

Views: **Recent** (table, sort Date descending).

### Areas

| Property | Type |
| --- | --- |
| Name | title |
| Focus | select: Most attention, Steady, Keep up |

One row per area from the interview. Each row's page gets a one-line purpose, then `## Open items` and `## Activity`.

### Projects (only when the person has projects)

| Property | Type |
| --- | --- |
| Name | title |
| Status | select: Planned, Active, On hold, Done |
| Area | relation → Areas (Projects) |
| Due | date |
| Next Milestone | text |
| Last activity | date |

Views: **All** (table, sort Last activity descending). Each row's page gets `## Status`, `## Open items`, `## Planned work`, `## Decisions` and `## Activity`.

### People

| Property | Type | Notes |
| --- | --- | --- |
| Name | title | |
| Email | email | |
| Phone | phone | |
| Level | select: 1, 2, 3, 4 | 1 family, 2 close friend, 3 would return a call, 4 acquaintance; the person sets it |
| Area | relation → Areas (People) | |
| Next Action | text | |
| Next Action Date | date | |

### Daily Journal

| Property | Type |
| --- | --- |
| Day | title (YYYY-MM-DD) |
| Date | date |

Views: **Recent** (table, sort Date descending). Each row holds `## Plan` (the day plan), then `## Wins`, `## What I did`, `## Notebook changes` and `## Tomorrow starts with` (the evening routine).

### Capture Log

| Property | Type | Notes |
| --- | --- | --- |
| Summary | title | one line |
| Date | date | |
| Source | select: Chat, Cowork, Claude Code, Phone | |
| Link | url | the chat or session link, when there is one |
| Likely home | text | the project, area or note it probably belongs to |
| Filed | checkbox | set by the evening sweep |

Views: **Unfiled** (table, Filed is unchecked, sort Date ascending).
