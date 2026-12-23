# SuperA11y Skills

Accessibility checks for coding agents. After every UI change, your agent checks the page on your local dev server in a real browser, sees only the problems its change introduced, and fixes them before it says the task is done. You do not need to know accessibility rules, and you do not have to ask.

The browser runs on your machine: axe-core, IBM Equal Access, a real keyboard walk (traps, hidden and obscured focus, focus-ring contrast), reflow at 320×256 and text spacing. Each run is compared with a starting point (a baseline) kept in your project's `.a11y/` folder. Our server judges what the browser measured, so the checks need a free account.

This repo holds the skill and the plugin settings. The check itself is the [`supera11y`](https://www.npmjs.com/package/supera11y) package on npm, which the plugin starts with `npx`.

## Skill

| skill | use it to |
|---|---|
| [`supera11y`](skills/supera11y/SKILL.md) | check every page a UI change touches: record a baseline with `audit` before editing, `verify` after, fix each new finding with `get_fix`, and report what was checked, fixed and left open. Covers dialogs, menus and tabs (`steps`), pages behind a sign-in, and what not to fix. |

## Install as a plugin (skill and MCP server together)

In Claude Code:

```
/plugin marketplace add superA11y/skills
/plugin install supera11y@supera11y
```

Cursor and Codex read the same repo (`.cursor-plugin/`, `.codex-plugin/`).

## Install the parts yourself

The MCP server:

```bash
# Claude Code
claude mcp add supera11y -- npx -y supera11y
```

For other agents, add a stdio server that runs `npx -y supera11y` (see [`mcp.json`](mcp.json)). It needs Node 20 or later, and downloads a browser on first run if Google Chrome is not installed.

Then connect your machine once. Your browser opens; sign in and approve:

```bash
npx -y supera11y connect
```

The skill, into every coding agent the CLI finds on your machine:

```bash
npx skills add superA11y/skills
```

For an agent that does not load skills, paste [`AGENTS-snippet.md`](AGENTS-snippet.md) into the project's `AGENTS.md` or `CLAUDE.md`. Using both is fine and makes the check more likely to run.

## Pages behind a sign-in

Run this yourself and sign in to your app in the browser it opens:

```bash
npx -y supera11y session http://localhost:3000/login
```

The session is saved in `.a11y/` and ignored by git. Neither the tool nor the agent ever sees your password.

## What is uploaded

Nothing until you run `npx -y supera11y connect` and sign in to a SuperA11y workspace, which the full check needs. Each run then sends what the browser measured, so our server can judge it (that is not kept), and uploads its findings, screenshots and a small picture of the page, so you can see history in the dashboard. `npx -y supera11y disconnect` stops both; what is left is a basic result from axe-core and IBM Equal Access.

## What it does not tell you

These are automated checks. They cover part of the WCAG 2.2 A and AA criteria; the rest needs a person. With nothing found, the agent says "no issues found by these checks", never that a page is accessible or compliant.

## Licence

The skill and plugin settings in this repo are MIT. The `supera11y` npm package has its own terms.

Support: [open an issue](https://github.com/superA11y/skills/issues) or write to support@supera11y.com.
