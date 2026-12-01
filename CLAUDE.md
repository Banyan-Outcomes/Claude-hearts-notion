# Working in this repo

This repo is the Banyan Roots plugin for Claude. The plugin is the repository root: `.claude-plugin/plugin.json` is the manifest, and `skills/`, `commands/`, `hooks/` and `.mcp.json` sit beside it. It must stay installable on claude.ai and in Cowork, so:

- Keep it to Markdown and JSON. No build step, no scripts a user has to run, and never a top-level `bin/` folder (it stops claude.ai and Cowork from installing the plugin).
- Keep every file under 256 KB and the plugin under 512 files, the limits Anthropic's directory checks.
- `plugin.json`'s `name` (`banyan-roots`) is permanent. Raise `version` in both `plugin.json` and `marketplace.json` for every release, and add an entry to `CHANGELOG.md`.

How the skills fit together:

- `skills/notebook` is the only skill that knows how storage works. Every other skill loads it first and works through its operations. Notion details belong in `skills/notebook/references/notion.md`, not in other skills.
- Skills never hard-code names or IDs. Everything comes from the Config page in the person's notebook; `skills/notebook/references/config.md` defines it. If you add a Config key, document it there, and if it changes the schema, bump `schema` and add a migration to `skills/upgrade`.
- `skills/setup/references/structure.md` holds the defaults for anything setup creates. Adopted databases keep their own names, so skills read property names from Config, never from the defaults.
- Commands in `commands/` are thin entry points into skills.

Rules for everything in this repo and everything the skills write:

- Never put personal names, client names, email addresses or real Notion IDs into skills, docs or examples. Use invented names (Alex, Dana, Jordan) and placeholder URLs.
- Plain sentences in a middle register, dates as YYYY-MM-DD, and no em dashes.
- Before a release, run `claude plugin validate .` from the repository root, and test setup on a clean Claude account with a fresh Notion workspace and with one that already has a task database.
