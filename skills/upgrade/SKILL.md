---
name: upgrade
description: Bring a Banyan Roots notebook up to date after the plugin updates, by comparing Config's schema version with the plugin's and making the notebook changes the new version needs, after showing them. Use on /upgrade, or when another Banyan Roots skill reports that Config's schema is older than the plugin's.
---

# Upgrade

The plugin updates itself through its marketplace. The notebook doesn't: when a new version needs a new database, property, view or page, this skill makes those changes, with a yes.

## The current schema

This version of Banyan Roots uses Config schema **1**. A Config with `schema: 1` is current, and this skill only checks that everything Config points to still exists (the same check as `/setup`'s repair).

## Steps

1. Load the `notebook` skill and read Config.
2. Compare Config's `schema` with the current schema above. If they match, run the repair check, report in one line, and stop.
3. If Config's schema is older, list each change between its version and the current one (from the Changes section below) as a numbered list: what will be added or changed in the notebook, and why. Nothing the person already has is renamed or removed.
4. On a yes, make the changes, update Config's `schema` and any new keys, and update the Map.
5. Report what changed, with links.

If Config's schema is newer than this skill knows, say the plugin is older than the notebook, suggest updating the plugin (Customize, Plugins, Check for updates), and stop.

## Changes

- **Schema 1** (version 1.0.0): the first version. Nothing to migrate.
