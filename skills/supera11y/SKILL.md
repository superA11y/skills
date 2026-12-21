---
name: supera11y
description: Check the accessibility of UI you are changing, on the project's running local dev server, and fix what the change broke. Use whenever you create or change anything a user sees or operates in a web app — a component, page, layout, form, dialog, menu, tabs, table, styles or CSS, markup, templates (JSX, TSX, Vue, Svelte, HTML), or text and images in the interface. Use it when you start such work and again before you say the task is done, even when the user did not mention accessibility. Not for backend-only changes, tests, docs or config.
---

# SuperA11y accessibility check

Whenever you change anything a user sees or operates in a web app, check the affected pages on the running local dev server with the `supera11y` MCP tools before saying the task is done — even if the user did not mention accessibility. Skip it for backend-only changes, tests, docs and config.

Follow the MCP server's own instructions and tool descriptions (`audit`, `verify`, `get_fix`, `set_baseline`) for the exact steps, how to reach interactive states, how to handle results, and what to report. If those tools are not available, say once that SuperA11y is not installed and carry on — never claim a check you did not run.
