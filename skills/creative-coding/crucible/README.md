# crucible

Skills from [codepawl/crucible](https://github.com/codepawl/crucible) at commit [`c03b6b0`](https://github.com/codepawl/crucible/tree/c03b6b0263125653005e081ace80b0c41a2c29fc), copied into SOYL Hub on 2026-11-29. Licence: MIT.

> 3D engine that AI agents drive

All credit goes to the authors of codepawl/crucible. Each folder is the upstream skill unchanged, with its licence file added when it had none; build caches and plugin manifests are left out.

| Skill | What it does | Licence |
|---|---|---|
| [build-crucible-scene](build-crucible-scene/) | Build, light, film and refine 3D scenes through the Crucible MCP server (npm package @codepawlhq/crucible). Use when an agent has the scene_* tools and must model parts… | MIT |
| [render-crucible-media](render-crucible-media/) | Export a Crucible scene to PNG stills, render passes or an MP4 through the MCP render job tools (scene_render_submit, scene_render_status, scene_render_result) of the… | MIT |

Install one with the [skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add https://github.com/SOYL-AI/soyl-skills-hub/tree/main/skills/creative-coding/crucible/build-crucible-scene -g -a claude-code
```

Back to [Creative coding](../../../catalog/creative-coding.md)
