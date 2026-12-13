# ax

Skills from [google/ax](https://github.com/google/ax) at commit [`66849e5`](https://github.com/google/ax/tree/66849e5d2a5c250d1260f0d133e64d2684be3d3e), copied into SOYL Hub on 2026-12-12. Licence: Apache-2.0.

> Agent Executor (AX) is Google's open agentic orchestration runtime

All credit goes to the authors of google/ax. Each folder is the upstream skill unchanged, with its licence file added when it had none; build caches and plugin manifests are left out.

| Skill | What it does | Licence |
|---|---|---|
| [substrate](substrate/) | How AX depends on Agent Substrate (modules, address contract, mocks, version bumps, E2E pin). Load when touching internal/substrate, bumping Substrate, or triaging make… | Apache-2.0 |

Install one with the [skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add https://github.com/SOYL-AI/soyl-skills-hub/tree/main/skills/dev-workflow/ax/substrate -g -a claude-code
```

Back to [Developer workflow](../../../catalog/dev-workflow.md)
