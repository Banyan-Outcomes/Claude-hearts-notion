# The Config page

Config is a Notion page titled `Banyan Roots Config`, kept under the System page that setup creates. Setup writes it; the upgrade skill changes its schema; the person can edit it by hand. Its body is:

1. The marker line `banyan-roots-config` as the first line, so search can confirm the page.
2. One sentence: "Banyan Roots reads this page to find everything in this notebook. Edit it if you move or rename something, or run /setup to rescan."
3. One code block in YAML, as below.

Keep it short (under about 3 KB) so every skill can read it cheaply.

## Example

```yaml
schema: 1
notebook: notion
owner:
  name: Alex Rivera
  first_name: Alex
  emails: [alex@example.com]
  timezone: America/Chicago
pages:
  home: https://www.notion.so/0123456789abcdef0123456789abcdef      # dashboard at the top
  inbox: https://www.notion.so/...
  goals: https://www.notion.so/...
  map: https://www.notion.so/...
  working_with_me: https://www.notion.so/...
  run_log: https://www.notion.so/...
  archive: https://www.notion.so/...
  setup: https://www.notion.so/...
areas:
  source: database            # database (rows of the Areas database) or pages (existing plain pages)
  list:
    - {name: Work, page: https://www.notion.so/...}
    - {name: Home, page: https://www.notion.so/...}
    - {name: Health, page: https://www.notion.so/...}
databases:
  todo:
    data_source: collection://...
    open_view: view://...       # a view showing open rows only
    title: Task
    horizon: {property: Horizon, today: Today, this_week: This Week, this_month: This Month, waiting: Waiting On, someday: Someday}
    done: {property: Done, type: checkbox}      # or {property: Status, type: status, value: Done}
    due: Due
    category: Category
    person: Person
    area: Area
    project: Project            # null when there is no Projects database
  notes:
    data_source: collection://...
    recent_view: view://...
    title: Name
    date: Date
    area: Area
    project: Project
  people:
    data_source: collection://...
    title: Name
    email: Email
    level: Level                # 1 family, 2 close friend, 3 would return a call, 4 acquaintance; null if absent
    next_action: Next Action
    next_action_date: Next Action Date
  projects:                     # null when the person has no projects
    data_source: collection://...
    all_view: view://...
    title: Name
    status: {property: Status, active: [Active], planned: [Planned], on_hold: [On hold], done: [Done]}
    area: Area
    due: Due
    next_milestone: Next Milestone
    last_activity: Last activity
  daily_journal:
    data_source: collection://...
    recent_view: view://...
    title: Day
    date: Date
  capture_log:
    data_source: collection://...
    open_view: view://...       # rows not yet filed
    title: Summary
    date: Date
    source: Source
    link: Link
    likely_home: Likely home
    filed: Filed
categories: [Work, Home, Family, Health, Money, Personal]
category_rule: "Work for anything about a job or client; Home for the house; Family for family logistics; Health for health and fitness; Money for bills, taxes and accounts; otherwise Personal."
calendars: [google, microsoft]   # calendar connectors to read for meetings; [] when none
never_write: [https://www.notion.so/...]   # the person's own journal and any page they want left alone
extensions: []
conventions: {}                  # overrides of the notebook skill's conventions, rarely used
```

## What each key means

- **schema**: the Config format version. The upgrade skill compares it with the plugin's and migrates.
- **notebook**: `notion` in 1.0. Later versions add `google` and `obsidian`.
- **owner**: who the notebook belongs to. `emails` let skills recognize the person's own address in calendar invites.
- **pages**: page URLs. `home` holds the dashboard at its top. `goals` is the person's page; only the plan skill writes its month and week sections.
- **areas**: the person's areas of life. With `source: database`, each area is a row in the Areas database (setup's default). With `source: pages`, each area is an existing plain page the person already had, adopted during setup.
- **databases**: each database Banyan Roots uses, with the property names in that database. Adopted databases keep their own names, which is why skills read names from here and never assume the defaults. A key set to `null` means the notebook doesn't have that database, and skills skip what depends on it.
  - `horizon` maps the plugin's five horizons to the values of one select or status property. Values the database doesn't have are left out, and skills fall back on due dates.
  - `done` says how a finished to-do is marked: a checkbox, or a status property's value.
  - `projects` is optional. With no Projects database, notes and to-dos link only to areas, and the planners plan from to-dos, calendar and goals.
- **categories** and **category_rule**: the To Do List's Category values and the one-sentence rule for choosing one.
- **calendars**: which calendar connectors to read. Empty means plan around what the person says.
- **never_write**: pages no skill writes to.
- **extensions**: a list of `{skill: plugin-name:skill-name, at: [setup, day-plan, week-plan, month-plan, eod], name: Heading}` entries. See the notebook skill's Extensions section.
- **conventions**: rare overrides, such as `waiting_follow_up_days: 5`.

## Editing Config

Fetch the page, change only the YAML lines that need changing with an exact-match update, and keep the marker line and the sentence. After a change, re-read Config before using it.
