# obsidian-skills

Skills from [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) at commit [`9c9560a`](https://github.com/obsidianmd/obsidian-skills/tree/9c9560a870fd490b0e1a847f2c8401a50e2d931d), copied into SOYL Hub on 2026-12-12. Licence: MIT.

> Teach your agent to use Obsidian and open formats including Markdown, Bases, JSON Canvas.

All credit goes to the authors of obsidianmd/obsidian-skills. Each folder is the upstream skill unchanged, with its licence file added when it had none; build caches and plugin manifests are left out.

| Skill | What it does | Licence |
|---|---|---|
| [defuddle](defuddle/) | Extract clean Markdown from HTML pages with Defuddle CLI. | MIT |
| [json-canvas](json-canvas/) | Create and edit JSON Canvas files (.canvas) with nodes, edges, groups, and connections. Use when working with .canvas files, creating visual canvases, mind maps… | MIT |
| [knap](knap/) | Render Markdown from templates and structured data using Knap CLI. Use when the user asks to apply a Knap template, turn JSON or CSV data into notes, batch-generate… | MIT |
| [obsidian-bases](obsidian-bases/) | Create and edit Obsidian Bases (.base files) with views, filters, formulas, and summaries. Use when working with .base files, creating database-like views of notes, or… | MIT |
| [obsidian-cli](obsidian-cli/) | Interact with Obsidian vaults using the Obsidian CLI to read, create, search, and manage notes, tasks, properties, and more. Also supports plugin and theme development… | MIT |
| [obsidian-headless](obsidian-headless/) | Sync and publish Obsidian vaults from the command line with Obsidian Headless (`ob`), without the desktop app. Use when the user wants to set up or run Obsidian Sync or… | MIT |
| [obsidian-markdown](obsidian-markdown/) | Create and edit Obsidian Flavored Markdown with wikilinks, embeds, callouts, properties, and other Obsidian-specific syntax. Use when working with .md files in Obsidian… | MIT |

Install one with the [skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add https://github.com/SOYL-AI/soyl-skills-hub/tree/main/skills/dev-workflow/obsidian-skills/defuddle -g -a claude-code
```

Back to [Developer workflow](../../../catalog/dev-workflow.md)
