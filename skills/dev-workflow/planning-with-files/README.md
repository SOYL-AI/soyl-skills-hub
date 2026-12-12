# planning-with-files

Skills from [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) at commit [`0873f1d`](https://github.com/OthmanAdi/planning-with-files/tree/0873f1d4c7d64894ecf8cccf1e62b37af69a689d), copied into SOYL Hub on 2026-12-12. Licence: MIT.

> Planning with Files (PWF) is a Markdown planning skill for AI coding agents. Resume work after a context reset, keep parallel tasks separate and record what was tested. Works with Claude Code, Codex, Cursor, OpenCode, GitHub Copilot, Hermes Agent and Pi.

All credit goes to the authors of OthmanAdi/planning-with-files. Each folder is the upstream skill unchanged, with its licence file added when it had none; build caches and plugin manifests are left out.

| Skill | What it does | Licence |
|---|---|---|
| [planning-with-files](planning-with-files/) | Persistent file-based planning for multi-step AI-agent work. Keeps task_plan.md, findings.md, and progress.md on disk; lifecycle hooks inject selected project planning… | MIT |
| [planning-with-files-ar](planning-with-files-ar/) | تخطيط مستمر قائم على الملفات لعمل وكلاء الذكاء الاصطناعي متعدد الخطوات. يحتفظ بملفات task_plan.md و findings.md و progress.md على القرص، وتحقن خطافات دورة الحياة سياق… | MIT |
| [planning-with-files-de](planning-with-files-de/) | Persistente dateibasierte Planung für mehrstufige Arbeit mit KI-Agenten. Hält task_plan.md, findings.md und progress.md auf dem Datenträger; Lebenszyklus-Hooks speisen… | MIT |
| [planning-with-files-es](planning-with-files-es/) | Planificación persistente basada en archivos para tareas multipaso de agentes de IA. Mantiene task_plan.md, findings.md y progress.md en disco; los hooks del ciclo de… | MIT |
| [planning-with-files-zh](planning-with-files-zh/) | 用于多步骤 AI 代理工作的持久化文件规划系统。将 task_plan.md、findings.md 和 progress.md 保存在磁盘上，生命周期钩子会注入选定的项目规划上下文。自动恢复只读取项目规划文件。只有显式运行 session-catchup.py --metadata 才会检查本机同项目的会话元数据；--replay… | MIT |
| [planning-with-files-zht](planning-with-files-zht/) | 用於多步驟 AI 代理工作的持久化檔案規劃。將 task_plan.md、findings.md 與 progress.md 保存在磁碟上，生命週期鉤子會注入選定的專案規劃內容。自動恢復只讀取專案規劃檔案；只有明確執行 session-catchup.py --metadata… | MIT |
| [secure-planning-with-files](secure-planning-with-files/) | Explicit Linux file-based planning for multi-step tasks. Maintains bounded untrusted Markdown notes under a selected plan ID without hooks, session-history replay, or… | MIT |

Install one with the [skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add https://github.com/SOYL-AI/soyl-skills-hub/tree/main/skills/dev-workflow/planning-with-files/planning-with-files -g -a claude-code
```

Back to [Developer workflow](../../../catalog/dev-workflow.md)
