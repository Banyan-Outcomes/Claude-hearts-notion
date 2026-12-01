# Extensions

An extension is a skill from another installed plugin that adds one step to Banyan Roots at a named point. It is how anything outside the core (time tracking, email filing, a code log, a habit tracker) joins the plans and the evening routine without changing Banyan Roots itself.

## The points

| Point | When it runs | What the extension returns |
| --- | --- | --- |
| `setup` | At the end of setup's stage 9 | Any pages or databases it created, for the report. It may add its own keys to Config under its own name. |
| `day-plan` | In the day plan's Step 3, before the plan is shown | Lines to add to the plan (a block, a number, a warning), under the extension's heading |
| `week-plan` | In the week plan's Step 3 | The same, for the week |
| `month-plan` | In the month plan's Step 3 | The same, for the month |
| `eod` | Step 9 of the evening routine | A short report section, and any pages it changed |

## Registering one

Add an entry to the `extensions` list in the Config page's YAML:

```yaml
extensions:
  - skill: my-plugin:habit-check
    at: [day-plan, eod]
    name: Habits
```

- `skill` is the plugin-qualified skill name, as it appears when you type `/` in Claude.
- `at` lists the points where it runs.
- `name` is the heading its output appears under.

An extension's own setup skill can add this entry itself, after showing the person the change.

## Writing one

An extension is an ordinary skill in its own plugin. When Banyan Roots calls it, the conversation already has Config read and the notebook skill loaded, so the extension can use the notebook's operations and conventions. It should:

- read Config (and its own keys there, if it added any);
- do one thing and return a few lines, under its name;
- follow the person's Working with me page when it writes anything they will read;
- write to the notebook only what it owns, and queue any page it changes on the Skill Run Log;
- save nothing during a plan before the person says yes to the plan.

If an extension listed in Config isn't installed, Banyan Roots says so in one line and carries on.
