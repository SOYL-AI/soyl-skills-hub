# doop

Skills from [doop-design/doop](https://github.com/doop-design/doop) at commit [`3ea788c`](https://github.com/doop-design/doop/tree/3ea788cc821ccdc91a8359e4e25fefba7b6f4646), copied into SOYL Hub on 2026-12-12. Licence: AGPL-3.0.

> The open-source alternative to Paper.design. A multiplayer design canvas where humans and AI agents design together, live. MCP built in.

All credit goes to the authors of doop-design/doop. Each folder is the upstream skill unchanged, with its licence file added when it had none; build caches and plugin manifests are left out.

| Skill | What it does | Licence |
|---|---|---|
| [doop-design](doop-design/) | Create, inspect, and refine HTML designs on a shared Doop canvas. Use when the user asks to work in Doop, provides a Doop canvas URL, or asks to implement a design from… | AGPL-3.0 |
| [local-app](local-app/) | Get the doop app running locally for the user to try a change in their own Chrome, seeded and signed in, several apps side by side (a branch next to main, dev or… | AGPL-3.0 |

Install one with the [skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add https://github.com/SOYL-AI/soyl-skills-hub/tree/main/skills/design-skills/doop/doop-design -g -a claude-code
```

Back to [Design](../../../catalog/design-skills.md)
