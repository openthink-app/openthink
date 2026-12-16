---
name: build-app
description: Build a small working tool in OpenThink, such as a tracker, form, calculator or dashboard, backed by a data table. Use when the user wants an app, an interactive page or a dashboard in OpenThink.
---

# Build an app in OpenThink

## Choose the form

- One screen, such as a calculator or a chart: `create_html_page`.
- Several screens, roles or a deploy step: `create_app`.

Call `get_docs` with topic `html` before you write code. Call it with topic `table` before you create a table.

## Steps

1. **Agree on the job.** Who uses it, and what do they do in the first ten seconds? Build that and nothing else.
2. **Check the design system.** Call `list_design_systems`. If the space has one, read it with `get_design_system` and use its tokens and components.
3. **Create the table** with `create_table` when data must be kept. The page cannot keep lasting data in local storage.
4. **Write the page.** Read and write rows with `think.executeSql`. Split large code into files instead of squeezing it into one.
5. **Respect view-only users.** Hide add, edit and delete controls when `think.capabilities.canEdit` is false.
6. **Look at it.** Call `render_page` and check the picture: text that is cut off, empty states, a narrow screen. Fix it, then look again.
7. **Hand it over.** Give the user the `url`.

## Keep it safe

- Never put an API key in page code. Anyone who can open the page can read it. Use a Function with a secret, and let the user enter the secret themselves.
- Ask before you deploy, or open the app to people outside the space.
