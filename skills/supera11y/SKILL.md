---
name: supera11y
description: Check the accessibility of UI you are changing, on the project's running local dev server, and fix what the change broke. Use whenever you create or change anything a user sees or operates in a web app - a component, page, layout, form, dialog, menu, tabs, table, styles or CSS, markup, templates (JSX, TSX, Vue, Svelte, HTML), or text and images in the interface. Use it when you start such work, to record the starting point, and again before you say the task is done, even when the user did not mention accessibility. Not for backend-only changes, tests, docs or config.
---

# Accessibility check for UI changes

The accessibility check is a local MCP server with four tools: `audit`, `verify`, `get_fix` and `set_baseline` (your client may show them with a server prefix). It opens a page of the running dev server in a real browser, runs rule engines and a keyboard walk, and compares the result with a recorded starting point (the baseline), so you see only what your change introduced.

The user probably does not know accessibility rules and will not ask for this. Run it anyway: a missing label or a keyboard trap is a bug you shipped, and nothing else in the task will catch it. A check takes about 4 to 6 seconds per page on a small app, so time is not a reason to skip it.

If the four tools are not available, say once that the accessibility check is not installed (`claude mcp add supera11y -- npx -y supera11y`, or see github.com/superA11y/skills) and carry on. Do not claim a check you did not run.

## When to run it

Run it when you change anything a user sees or operates, before you say the task is done. Skip it for backend-only changes, tests, docs and config: they do not change the page.

## The two tools you call most

| Tool     | When                                   | What it does                                                |
| -------- | -------------------------------------- | ----------------------------------------------------------- |
| `audit`  | Once per route, **before** you edit it | Checks the page and saves every finding as the baseline.    |
| `verify` | **After** every edit                   | Checks the page and returns what differs from the baseline. |

Never call `audit` or `set_baseline` after an edit to make new findings go away. Both overwrite the baseline, so the problems you introduced would be recorded as "already there" and hidden from every later check.

## Steps

**1. Find the route and the URL.** Work out which page or pages show the code you are changing, and the dev server address (package scripts, the README, or a server already running). If the server is not running, start it the way the project does, in the background; if you cannot tell how, ask the user once. Check only local or test URLs the project itself uses, never a production site. If a changed component appears on many pages, check one or two representative ones and say which.

**2. Before editing, record the starting point.** Call `audit` with the page's `url` (full URL, for example `http://localhost:3000/settings/team`). If the route already has a baseline you do not need to: go straight to editing, and `verify` will tell you (`hasBaseline`).

**3. Edit, then call `verify`** with the same `url` and the same `steps`.

**4. Fix what you introduced.** Each item in `added` is one problem: one element failing one requirement, however many rules and screen sizes reported it. For each, call `get_fix` with its `groupId`. It returns the element, `why` it fails, `howToFix` and a `screenshotPath`. Edit the code yourself, then call `verify` again. Use ids from the latest `verify` only: `get_fix` reads the last run of the route.

**5. Stop** when `added` is empty, or after three rounds on the same finding. Do not loop further or weaken the UI to silence a finding; report what is left and why you could not fix it.

**6. Report** (see "What to tell the user").

## States: dialogs, menus, tabs, error messages

The check sees only what is on the page when it runs. A closed dialog is not checked. To check a state, pass `steps` that reach it, finding elements by role and accessible name as a user would:

```json
{
  "url": "http://localhost:3000/settings/team",
  "steps": [{ "click": { "role": "button", "name": "Invite teammate" } }],
  "waitFor": "Invite a teammate"
}
```

Other steps: `{ "fill": { "role": "textbox", "name": "Email", "value": "not-an-email" } }`, `{ "press": "Enter" }`, `{ "waitForUrl": "..." }`, `{ "wait": 300 }`, and `{ "clickSelector": "..." }` for an element with no role and name. The steps are part of the route's identity: the page with steps and the page without are two routes with two baselines, so pass exactly the same steps every time. Never put a password, token or other secret in a `fill` value; steps travel through tool calls and logs. Requests that would change data (POST, PUT, PATCH, DELETE) are blocked during a check; leave `allowWrites` off unless the user asks for it.

## If the edit is already made and there is no baseline

`verify` returns `hasBaseline: false` and puts every finding on the page in `added`. Most of them were there before you came, so do not treat them all as yours and do not start fixing the whole page.

1. Fix the findings on elements you added or changed in this task (compare each `element` and `summary` with your diff). When you cannot tell, call `get_fix` and look.
2. Call `verify` again and confirm those are gone.
3. If every finding that remains is on code you did not touch, call `set_baseline` (same `url` and `steps`) to record them as the starting point, and tell the user you did and how many there were. If you are unsure about any of them, do not record anything: list them and ask.

## Reading a `verify` result

- `added`: confirmed failures that are new, one item per problem. These are yours to fix. An item lists the screen sizes it was found at (`viewports`) and the rules that reported it (`rules`); fix it once.
- `addedNeedsReviewCount`: new problems the check is unsure about. By default you get only the count, because most are noise. Do not fix them blindly. Mention the count. Call `verify` with `detail: "all"` to read them only when your change plausibly caused them (you touched that kind of element) or the user asks.
- `resolved`: confirmed failures from the baseline that are gone. Worth mentioning. `resolvedNeedsReviewCount` counts uncertain baseline findings that are no longer reported; that is not a fix, and renaming an element alone moves this count and `addedNeedsReviewCount`.
- `unchangedCount`: problems that were there before. Do not fix them unless asked, since that widens the change the user asked for; offer instead. `widenedCount` says how many of them another rule or screen size now reports too; they are not new.
- `outsideBaselineCount`, `notComparedCount`: problems that could not be compared because the baseline covers different viewports or checks. Mention them if not zero.
- `problems`: parts of the check that did not run. Tell the user; a check that did not run found nothing, which is not the same as nothing being wrong.
- `coverage.text`: what these checks do and do not cover. Use it in your report.

The default viewports are desktop (1280x1024) and a zoomed one (320x256); an item names its `viewports`.

## Errors

- `unreachable`: the dev server is not running, the port or path is wrong, or you are in a container where `localhost` is another machine. Read `hint`, fix it and retry.
- `signed-out`: the page needs a sign-in. Ask the user to run `npx -y supera11y session <url>` themselves and sign in to their app in the browser it opens. Never ask for, accept or type a password, even if one is offered.
- `step-failed`: a step did not find its element. Read the page's code for the real role and name, correct the step and retry.
- `unknown-finding`, `no-last-run`: run `verify` again and use the ids it returns.
- `no-browser`, `timeout`, `bad-baseline`: report the `message` to the user; do not delete a baseline file on your own.

## What to tell the user

Say, in plain words: which route and state you checked and at which viewports; what the check found and what you fixed; what is still open and why; the needs-review count; how many earlier problems you left alone (offer to fix them); and anything that could not be checked. Then give the point of `coverage.text`: automated checks cover only part of the accessibility criteria, and the rest needs a person.

Never say the page "is accessible", "is compliant", "conforms", "is certified" or "passes WCAG": the check cannot establish that, and the user may repeat your words to a customer. With nothing found, say "no issues found by these checks".

## Example

Task: "add a role dropdown to the invite dialog". The dialog is on `/settings/team`, behind the "Invite teammate" button; the dev server is on port 3000.

1. `audit` with the `url` and `steps` shown above → 3 findings, saved as the baseline.
2. Edit the dialog component.
3. `verify` with the same `url` and `steps` → `added`: one item, "A combobox in the "Invite a teammate" dialog has no name"; `addedNeedsReviewCount`: 2; `unchangedCount`: 3.
4. `get_fix` with that item's `groupId` → the `<select>` has no label. Add a `<label>` tied to it.
5. `verify` again → `added` is empty.
6. Report: "I checked the invite dialog on /settings/team at desktop and zoomed sizes. The new dropdown had no label for screen readers; I added one and the check confirms it is fixed. Two new findings need a person to review and three earlier problems on the page are unchanged; I can look at either if you want. No other issues were found by these checks, which are automated and cover only part of the accessibility criteria."
