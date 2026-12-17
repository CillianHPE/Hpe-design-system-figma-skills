# HPE design system Figma skills

Skills for building and checking Figma work with the HPE design system. They are plain Markdown instructions that an AI agent reads, and they need the Figma MCP server.

## Skills

| Skill | What it does |
| --- | --- |
| [`hpe-figma`](hpe-figma/) | Builds and audits HPE components in Figma, such as data tables and the Data composition (toolbar, table and pagination). Also binds tokens, tidies layers and keeps a list of gotchas. |

## Requirements

- An agent that supports skills, such as GitHub Copilot.
- The Figma MCP server, connected to your Figma account.
- Edit access to the Figma file you are working in, with the HPE Design System Components V2 library available.

## Install

```sh
git clone https://github.com/CillianHPE/Hpe-design-system-figma-skills.git
mkdir -p ~/.copilot/skills
ln -s "$(pwd)/Hpe-design-system-figma-skills/hpe-figma" ~/.copilot/skills/hpe-figma
```

For another agent, link the folder into that agent's skills folder instead. Start a new session afterwards so the skill is loaded.

## Update

```sh
cd Hpe-design-system-figma-skills && git pull
```

## Use

Ask in plain words and give a Figma URL to work in. For example:

> Build a Data composition in [Figma frame URL]: toolbar, table and pagination. Columns: a checkbox column, Name, Status, Capacity in GB, Usage in %, Owner. 6 records, with 1 missing Owner value.

> Audit the data table in [Figma frame URL] and change nothing.

The first prompt is also the standard test. Run it after changing a skill, then run the second prompt on the result.

## Contribute

Open a pull request. To add a component, follow "Add a component" in [`hpe-figma/README.md`](hpe-figma/README.md). A gotcha added while working is saved only in your local copy, so commit it and open a pull request to share it.
