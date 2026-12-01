# Changelog

## 1.0.0 (2026-12-01)

The first release as a Claude plugin, named Banyan Roots. It replaces the earlier "Notion Chief of Staff" templates in this repository.

- **Installs from a Claude app.** Add the repository as a marketplace under Customize, Plugins, or upload it as a zip. The Python render step, `config.toml`, `ids.json` and the `cos-install` installer are gone.
- **Setup scans and adapts.** A resumable ten-stage setup scans the person's existing Notion, adopts databases and pages that already do a job (keeping their names), interviews the person, builds only what is missing, and runs their first month, week and day plans.
- **Config lives in the notebook.** Skills hold no personal data; every skill reads a Config page in Notion.
- **A notebook layer.** One `notebook` skill holds all the storage mechanics, so other notebooks (Google Workspace, Obsidian) can be added later.
- **Core only, and it works without projects.** Notes, Areas, To Do List, People, Goals, Daily Journal, Inbox and an optional Projects database. Client work, billing, email filing, GitHub and meetups are left out of the core.
- **Capture now, file tonight.** A one-line capture during a chat, filed by the evening routine, which also sweeps the day's chats for work that was never captured. A prompt hook asks for a capture at the end of Cowork and Claude Code sessions.
- **Working with me.** A page of the person's own planning rules (tone, motivation framework, the shape of their day, the never list) that every plan and report follows.
- **New skills**: capture, context, notebook, setup, upgrade, wins, reset. The three planners are one `plan` skill with three commands, and Inbox filing, page updates and the librarian are one `file` skill.
- **Extensions.** Other plugins can add a step to setup, the plans or the evening routine through Config.

Known gaps: not yet run end to end on a clean account by someone other than its author. Notion only.
