# Customizing

Banyan Roots is taught by editing your notebook, not the plugin. Every skill reads Config, the Map and Working with me before it acts, so a change there changes how every skill behaves.

| You want to | Change |
| --- | --- |
| Be planned with differently (tone, what keeps you going, never do X) | Working with me. Or say it in a plan ("never schedule calls before 10") and ask Claude to add it there. |
| Stop a to-do from being captured again | Tell Claude "that's not my to-do". It goes on the Not to-dos list on the Skill Run Log, and no skill adds it again. |
| Add an area of life | Add a row to Areas (or a page, if your areas are pages), then add it to Config's `areas` list, or run `/setup` and choose rescan. |
| Change to-do categories | Edit the Category options in your To Do List, then Config's `categories` and `category_rule`. |
| Start tracking projects | Run `/setup` and choose rescan; it will offer to create or adopt a Projects database. |
| Move or rename a page or database | Go ahead. The librarian notices and updates the Map and Config, or run `/setup` and choose repair. |
| Keep Claude out of a page | Add its link to Config's `never_write` list. |
| Add a step from another plugin to your plans | Add it to Config's `extensions` list. See `extensions.md`. |
| Change when the evening routine runs | Edit or recreate the scheduled task in Claude. |

## Editing Config by hand

Config is a page titled `Banyan Roots Config`, under System. Its YAML block is explained in the plugin's `skills/notebook/references/config.md`. Keep the first line (`banyan-roots-config`) as it is, since that is how the skills find the page.
