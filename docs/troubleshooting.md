# Troubleshooting

| Problem | What to do |
| --- | --- |
| The Banyan Roots skills don't appear when you type `/` | Check that the plugin is turned on under Customize, Plugins, and that Code execution and file creation is on under Settings, Capabilities. |
| "Banyan Roots isn't set up in this notebook" | Run setup. If you did, check that the Config page still exists and still starts with the line `banyan-roots-config`. |
| A skill can't reach Notion | Open Banyan Roots under Customize, Plugins, go to Connectors, and reconnect Notion. Make sure it has access to the workspace your notebook is in. |
| Two Notion connectors show up | You have Notion connected on its own and through the plugin. Either works; disconnect one if the duplicate tools bother you. |
| The day plan shows no meetings | Connect a calendar (Google Calendar or Microsoft 365) under Customize, Connectors, then run `/setup` and choose rescan so Config records it. |
| A page or database "can't be found" | It was probably moved or renamed. Run `/setup` and choose repair. |
| Notion refuses to add content | A Free workspace with two or more owners has hit Notion's block limit. Remove the extra owner or upgrade the workspace. |
| Query or rate limit errors | Wait a minute and try again. If it keeps happening, check that the views Config lists still exist; the skills use them to stay under Notion's limits. |
| Captures aren't happening in chat | Add the profile preference line setup gave you (Settings, instructions for Claude), and the notebook block to each Claude Project you use. The evening sweep catches the rest. |
| Duplicate to-dos or journal lines | Two evening runs probably overlapped. Keep one scheduled task, and don't run `/eod` by hand while it is running. |
| Setup stopped partway | Type `/setup` again. It reads its Setup page and resumes at the first unfinished stage. |
