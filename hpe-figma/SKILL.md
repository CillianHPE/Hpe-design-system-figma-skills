---
name: hpe-figma
description: Build, update, check and clean up Figma work made with the HPE design system. Covers HPE components such as data tables and the Data composition (toolbar, data table and pagination together), plus tokenizing (binding color, spacing and typography to HPE tokens), tidying layers, and the running list of Figma gotchas. Use when asked to create, assemble, audit or fix an HPE component or example in Figma, to tokenize or find hardcoded values, to tidy or clean up layers, to check an output against the gotchas, or when the user says "add a gotcha".
---

# HPE design system in Figma

This file routes a request to the files that hold the detail. Paths are relative to this file.

**Needs:** the Figma MCP server, and edit access to the file being changed. Nothing else.

## Steps

1. Get the scope: a Figma URL to a frame or page. Ask if it is missing.
2. Find the request in the tables below and read only those files.
3. Before building or editing, read `shared/gotchas.md`.
4. If the request is to check or audit, change nothing.
5. Verify the result by re-reading the nodes and taking a screenshot.

Load the Figma MCP server's `figma-use` guidance before calling `use_figma`, if it is available. Set `figma.skipInvisibleInstanceChildren = false` when reading.

## Components

| Component | Folder |
| --- | --- |
| Data table | `components/data-table/` |
| Data: toolbar, table and pagination together | `components/data/` |

Each folder has `rules.md` and `reference.md`. The same rules serve both jobs:

- **Create or update:** read `rules.md`, `reference.md` and `shared/components.md`, and follow every rule.
- **Check or audit:** read `rules.md` and `reference.md`, and report the rules that fail.
- **Search, no results, filters applied or sorting on a Data composition:** also read `components/data/states.md`.

If the component has no folder yet, say so, then work from `shared/components.md` and the live library.

## Tasks for any frame

| Ask | File |
| --- | --- |
| Bind tokens, or find hardcoded values | `shared/tokens.md` |
| Tidy or clean up layers | `shared/tidy.md` |
| Check an output against the gotchas, or add a gotcha | `shared/gotchas.md` |

## Never touch

- Main components, component sets and reference examples.
- Component instances' layer names. They keep the names from their source library.
- Anything outside the given scope.

## Reply

Keep it short, in this order, leaving out any part that is empty:

1. **Flags:** anything that needs a person.
2. **Changed:** each edited place as a named Markdown link to that exact node, with what changed. For an audit, say that nothing was changed.
3. **Still failing:** rules that do not pass yet.

Whenever a token is named, give its px value, for example `spacing/none` (0px). Use numerals for numbers.
