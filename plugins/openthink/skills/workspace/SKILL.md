---
name: workspace
description: Find, read, write and organize pages, tables and files in OpenThink (openthink.app). Use when the user mentions OpenThink, pastes an openthink.app link, or asks to save, find or edit something in their OpenThink space.
---

# Work in an OpenThink space

Use the tools of the OpenThink MCP server. If they are missing, ask the user to connect `https://mcp.openthink.app/mcp` and sign in.

## Find

1. Looking for words: `search_pages`. It ignores case and accents.
2. Looking around: `list_spaces`, then `list_folders` or `list_pages` for one space. Do not list everything at once.
3. Have a link or an id: `get_page` directly.

## Write

- Read with `get_page` before you change anything. Other people may be typing in the same page.
- Change a passage with `edit_page`. Copy the old text exactly as `get_page` returned it, and include enough of it to appear only once.
- Add to the end with `append_to_page`. Keep `update_page` for a full rewrite.
- The first line of a page is its title.
- Put a new page in the space and folder where it belongs. If you are not sure, leave both out and it goes to Drafts.

## Pick the right kind of item

| The user wants | Create |
|---|---|
| Notes, a plan, a wiki page | `create_page` |
| Records to filter, count or chart | `create_table` |
| A document to print or send | `create_doc` |
| Cells and formulas | `create_sheet` |
| A presentation | `create_slides` |
| A small interactive tool | `create_html_page` or `create_app` |

Tasks, Calendar and other plugins share three tools. Call `plugin_docs` first, then `plugin_read` or `plugin_write`.

## Ask first

Ask the user before you open a public link, share with someone, move things to the trash, delete rows or tasks, publish, or restore an old version.

## Syntax

Do not guess it. Call `get_docs` with no topic to see the list, or `search_docs` with a keyword.

## Finish

Give the user the `url` the tool returned, and say which space and folder the item is in.
