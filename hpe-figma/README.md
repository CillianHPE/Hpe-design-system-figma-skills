# hpe-figma

A skill for working in Figma with the HPE design system. This file is for people maintaining the skill. Agents start at `SKILL.md`.

## Install

Copy or clone this folder into your agent's skills folder, for example `~/.copilot/skills/hpe-figma`. It needs the Figma MCP server and nothing else.

## Layout

```
SKILL.md                 routes a request to the right files, and sets the reply format
shared/                  applies to every component
  components.md          using the latest published components, and the none tokens
  gotchas.md             mistakes to avoid, added to over time
  tokens.md              binding values to HPE tokens
  tidy.md                cleaning up layers
components/
  data-table/
    rules.md             the rules, used both to build and to audit
    reference.md         keys and properties, with a verified date
  data/                  toolbar, table and pagination together
    rules.md
    reference.md
    states.md            search, no results, filters applied and sorting
```

## Add a component

1. Copy `components/data-table/` to `components/<name>/`, using a lowercase name with hyphens.
2. Rewrite `rules.md` and `reference.md` for the new component.
3. Add 1 row to the Components table in `SKILL.md`, and name the component in its `description` so the skill triggers for it.

## Keep it lean

- `SKILL.md` only routes. Keep it under 60 lines.
- Write each rule once, as a statement that can be both followed and checked. There is no separate audit file.
- A rule that applies to more than 1 component goes in `shared/`.
- Facts that go stale (keys, property names, links) go in `reference.md`, not in `rules.md`.
- The rules must work without opening any link. Links are sources, not instructions.
- No scripts, packages or other skills as dependencies.
