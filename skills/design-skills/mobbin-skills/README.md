# mobbin-skills

Skills from [mobbin/skills](https://github.com/mobbin/skills) at commit [`29833bd`](https://github.com/mobbin/skills/tree/29833bd81a9d40dc35b95f5a591b4561787f040a), copied into SOYL Hub on 2026-11-29. Licence: MIT.

> Official Mobbin skills for designing and building UI with Mobbin, the industry standard in UI & UX design references for mobile apps, web apps, and websites

All credit goes to the authors of mobbin/skills. Each folder is the upstream skill unchanged, with its licence file added when it had none; build caches and plugin manifests are left out.

| Skill | What it does | Licence |
|---|---|---|
| [best-practices](best-practices/) | Tells your agent what Mobbin can and can't do and how the Mobbin skills work together, so it picks the right one or says when Mobbin isn't the right tool. Read it first… | MIT |
| [plain-writing](plain-writing/) | Makes every report a Mobbin skill writes read like a person wrote it, in plain interface terms. Use only when a Mobbin skill writes prose for the user or asks for this… | MIT |
| [redesign-screen](redesign-screen/) | Redesign any screen from patterns real apps ship. Share a screenshot, your code or a design file, and the skill finds how apps on Mobbin handle the same screen. Explore… | MIT |
| [search](search/) | Gets better results from every Mobbin search, so the references match what you're working on. Use before every call to search_screens, search_flows or search_sections… | MIT |

Install one with the [skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add https://github.com/SOYL-AI/soyl-skills-hub/tree/main/skills/design-skills/mobbin-skills/best-practices -g -a claude-code
```

Back to [Design](../../../catalog/design-skills.md)
