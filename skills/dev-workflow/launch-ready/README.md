# launch-ready

Skills from [Ansh-Vortex/launch-ready](https://github.com/Ansh-Vortex/launch-ready) at commit [`942aaae`](https://github.com/Ansh-Vortex/launch-ready/tree/942aaaebbe6e50e4307790decfe6f7359c8aaca5), copied into SOYL Hub on 2026-12-14. Licence: MIT.

> Pre-launch audit skill for Claude Code, Codex and Antigravity. Checks your website against 776 production-readiness checks, fixes what you approve, and gives a GO / NO-GO verdict with a launch plan.

All credit goes to the authors of Ansh-Vortex/launch-ready. Each folder is the upstream skill unchanged, with its licence file added when it had none; build caches and plugin manifests are left out.

| Skill | What it does | Licence |
|---|---|---|
| [launch-ready](launch-ready/) | Audits a website or web app before it goes live, then fixes the problems the user approves. It first works out what the project is, then checks everything that should be… | MIT |

Install one with the [skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add https://github.com/SOYL-AI/soyl-skills-hub/tree/main/skills/dev-workflow/launch-ready/launch-ready -g -a claude-code
```

Back to [Developer workflow](../../../catalog/dev-workflow.md)
