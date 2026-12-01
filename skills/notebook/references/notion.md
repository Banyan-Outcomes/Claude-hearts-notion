# Working in Notion

Banyan Roots reaches Notion through Notion's hosted connector (MCP server). Its tools are named like `notion-search`, `notion-fetch`, `notion-create-pages`, `notion-update-page`, `notion-move-pages`, `notion-query-data-sources`, `notion-create-database` and `notion-update-data-source`; in some apps they carry a prefix. If the person has both the plugin's bundled Notion connector and a Notion connector of their own, use whichever is connected.

## Before writing page content

Read Notion's Markdown spec once per conversation: fetch the resource `notion://docs/notion-flavored-markdown-spec` with the fetch tool. It shows how to write mentions of pages, dates and people, callouts, toggles, columns and checkboxes. Don't guess the syntax.

## How each operation is done

- **Find a page.** Use the URL in Config or on the Map first. Otherwise use `notion-search` with the name, accept a result only when its title clearly names the same thing and it sits where the Map says that kind of page lives, and fetch it to confirm. When two candidates fit equally, ask (or, in a scheduled run, leave a question under `## Waiting for <first name>` on the run log).
- **Read a section.** Fetch the page and take the text from the `## Section` heading to the next heading of the same level.
- **Replace a section.** Fetch the page, then use `notion-update-page` with `update_content`, quoting the section's current text exactly as `old_str` and the new text as `new_str`. Keep the heading. Never use `replace_content` on a page that holds the person's own writing or child pages.
- **Append an Activity line.** Insert after the last line of `## Activity` (`insert_content` with an anchor on that line), or at the end of the page when the section is missing (create the heading too). If the last Activity line already has today's date and the same source and topic, replace it instead of adding another.
- **Add a row (to-do, note, capture, journal day).** Use `notion-create-pages` with the database's data source as parent and the property names from Config. Create several rows in one call when you can.
- **Update a row.** `notion-update-page` with `update_properties`.
- **Query rows.** Prefer view mode: `notion-query-data-sources` with the view URL Config gives, which lists rows the way the view filters and sorts them. Rows mode and SQL mode can hit a workspace's query quota on some Notion plans, so use them only where a skill asks for a filter no view provides, and fall back to view mode or search if they fail.
- **Read or update a dashboard panel.** Fetch the home page. Everything above the page links is the dashboard. Find a panel by its heading and replace only what is inside it with `update_content`. Never move, add, remove or restyle a panel; the person arranges them.
- **Archive.** `notion-move-pages` to the Archive page.
- **Move a page** to where it belongs: `notion-move-pages`. Moving a page into a database makes it a row; set its properties afterward.

## Property formats

- Dates use the expanded form: `date:Due:start` with `YYYY-MM-DD`, and `date:Due:is_datetime` set to 0 for a plain date.
- Checkboxes take `__YES__` or `__NO__`.
- Relations take an array of page URLs.
- Select values must match an existing option exactly; check the schema (fetch the data source) when unsure.
- Formulas and rollups often come back as references rather than values. Work out what you need from the underlying properties.

## Things that go wrong

- **Child pages and databases inside a page appear as tags** in fetched content (`<page url=...>`, `<database url=...>`). Never remove one in an edit; removing the tag moves or deletes the child. If an edit would remove one, stop and tell the person.
- **`old_str` must match exactly.** Re-fetch the page if an update reports no match; the person may have edited it since.
- **Rate limits.** If a call returns a `rate_limited` error, wait the seconds it gives and retry once, then reduce how many calls you make in parallel.
- **Free workspaces with more than one owner** have a lifetime block limit; a write that fails with a block-limit error won't succeed on retry. Tell the person; a single-owner Free workspace has no such limit.
- **Search lags.** A page created a moment ago may not show up in search yet. Fetch it by URL instead.

## Notion Memory

The Notion connector can also read and write a Notion Memory area (an About page and a Memories database) that other AI apps connected to Notion can see. Banyan Roots writes there only when the person chooses it during setup, and only one pointer to Config.
