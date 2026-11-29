# munder-difflin

Skills from [HarnessMD/munder-difflin](https://github.com/HarnessMD/munder-difflin) at commit [`9344e4c`](https://github.com/HarnessMD/munder-difflin/tree/9344e4cd2d640fa16fb1654836ad498603a32745), copied into SOYL Hub on 2026-11-29. Licence: MIT.

> Coolest app to use agents. A local, multi provider and open source grok bot alternative. Build custom worlds for your claude code and codex like agents

All credit goes to the authors of HarnessMD/munder-difflin. Each folder is the upstream skill unchanged, with its licence file added when it had none; build caches and plugin manifests are left out.

| Skill | What it does | Licence |
|---|---|---|
| [capabilities](capabilities/) | Your capability catalog. Read it once at boot. Lists the date skills, the external integrations (reached via the loopback broker), the usage limits and the engines and… | MIT |
| [last30Days](last30days/) | Resolve "last30Days" to a concrete ISO date range relative to your run time — a rolling 30-day window ending today. Returns inclusive civil dates plus exact UTC instants… | MIT |
| [last7Days](last7days/) | Resolve "last7Days" to a concrete ISO date range relative to your run time — a rolling 7-day window ending today. Returns inclusive civil dates plus exact UTC instants… | MIT |
| [lastMonth](lastmonth/) | Resolve "lastMonth" to a concrete ISO date range relative to your run time — the previous full calendar month. Returns inclusive civil dates plus exact UTC instants so… | MIT |
| [lastQuarter](lastquarter/) | Resolve "lastQuarter" to a concrete ISO date range relative to your run time — the previous full quarter. Returns inclusive civil dates plus exact UTC instants so you… | MIT |
| [lastWeek](lastweek/) | Resolve "lastWeek" to a concrete ISO date range relative to your run time — the previous full week (Mon → Sun). Returns inclusive civil dates plus exact UTC instants so… | MIT |
| [lastYear](lastyear/) | Resolve "lastYear" to a concrete ISO date range relative to your run time — the previous full calendar year. Returns inclusive civil dates plus exact UTC instants so you… | MIT |
| [md-audit](md-audit/) | Read-only code quality audit — scan the current working directory for common issues (bugs, dead code, security hotspots, missing error handling) and return a prioritised… | MIT |
| [md-fetch-summarize](md-fetch-summarize/) | Fetch a URL and return a concise markdown summary of its content. Read-only: no files are written; the summary is returned as output only. Use when asked to "fetch and… | MIT |
| [md-hive-sync](md-hive-sync/) | Munder Difflin hive sync — runs the start-of-task hive protocol steps: reads memory.md, checks inbox/ for new messages, and reminds you to record durable facts in… | MIT |
| [temporal](temporal/) | Resolve ANY named time window — today, yesterday, thisWeek, lastWeek, last7Days, last30Days, last90Days, thisMonth, lastMonth, thisQuarter, lastQuarter, thisYear… | MIT |
| [thisMonth](thismonth/) | Resolve "thisMonth" to a concrete ISO date range relative to your run time — this month so far (1st → today). Returns inclusive civil dates plus exact UTC instants so… | MIT |
| [thisQuarter](thisquarter/) | Resolve "thisQuarter" to a concrete ISO date range relative to your run time — this quarter so far (quarter start → today). Returns inclusive civil dates plus exact UTC… | MIT |
| [thisWeek](thisweek/) | Resolve "thisWeek" to a concrete ISO date range relative to your run time — this week so far (Monday → today). Returns inclusive civil dates plus exact UTC instants so… | MIT |
| [thisYear](thisyear/) | Resolve "thisYear" to a concrete ISO date range relative to your run time — this year so far (Jan 1 → today). Returns inclusive civil dates plus exact UTC instants so… | MIT |
| [today](today/) | Resolve "today" to a concrete ISO date range relative to your run time — today. Returns inclusive civil dates plus exact UTC instants so you have temporal context… | MIT |
| [yesterday](yesterday/) | Resolve "yesterday" to a concrete ISO date range relative to your run time — yesterday. Returns inclusive civil dates plus exact UTC instants so you have temporal… | MIT |

Install one with the [skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add https://github.com/SOYL-AI/soyl-skills-hub/tree/main/skills/ai-platforms/munder-difflin/capabilities -g -a claude-code
```

Back to [AI platforms](../../../catalog/ai-platforms.md)
