# SkillEvaluator

Skills from [NVIDIA/SkillEvaluator](https://github.com/NVIDIA/SkillEvaluator) at commit [`faea417`](https://github.com/NVIDIA/SkillEvaluator/tree/faea417340a2a10ef9278c5f48ed6e68694a2398), copied into SOYL Hub on 2026-11-29. Licence: Apache-2.0.

> Multi-tier framework for evaluating AI agent skills and plugins with quality gates, security scanning, harness compatibility checks, semantic overlap detection, synthetic evaluation dataset generation, and live agent evaluation that measures how skills affect agent behavior. Ships reusable CI…

All credit goes to the authors of NVIDIA/SkillEvaluator. Each folder is the upstream skill unchanged, with its licence file added when it had none; build caches and plugin manifests are left out.

| Skill | What it does | Licence |
|---|---|---|
| [api-caller](api-caller/) | Call any REST API dynamically. Make GET, POST, PUT, DELETE requests to any endpoint with custom headers and JSON body. | Apache-2.0 |
| [calculator](calculator/) | Evaluate mathematical expressions and unit conversions. Handles arithmetic, percentages, exponents, and common unit conversions (temperature, distance, weight). No… | Apache-2.0 |
| [create-custom-grader](create-custom-grader/) | Use when converting an existing benchmark, rubric, verifier, task YAML/JSON, or domain check into SkillEvaluator BYOG/BYOT custom evaluation. | Apache-2.0 |
| [skillevaluator](skillevaluator/) | Run and interpret SkillEvaluator for agent skills. Use for any skill benchmark or eval - validating or scoring a SKILL.md, writing evals.json test cases or evals config… | Apache-2.0 |
| [task-list](task-list/) | Required for 4+ step requests; add tasks at start and update status after each step. | Apache-2.0 |
| [text-analyzer](text-analyzer/) | Analyze text content and produce statistics including word count, line count, character count, sentence count, average word length, and most frequent words. Use when… | Apache-2.0 |

Install one with the [skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add https://github.com/SOYL-AI/soyl-skills-hub/tree/main/skills/dev-workflow/SkillEvaluator/api-caller -g -a claude-code
```

Back to [Developer workflow](../../../catalog/dev-workflow.md)
