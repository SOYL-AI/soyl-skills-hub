# Developer workflow

Planning, testing, debugging, code review, memory and shipping.

570 skills here and 15 linked to their source, from 42 projects. [All categories](../CATALOG.md)

**To install a skill**, open it, copy the address from your browser and run `npx skills add <that address> -g -a claude-code`. More ways in [How to install](../README.md#install-a-skill). Skills marked ↗ live in their own repos: install them from there.

## googleworkspace-cli

[googleworkspace/cli](https://github.com/googleworkspace/cli) · Apache-2.0 · ★ 32.1k · 95 here

Google Workspace CLI — one command-line tool for Drive, Gmail, Calendar, Sheets, Docs, Chat, Admin, and more. Dynamically built from Google Discovery Service. Includes AI agent skills.

95 skills: see [the full list](dev-workflow--googleworkspace-cli.md).

## trailofbits-skills

[trailofbits/skills](https://github.com/trailofbits/skills) · CC0-1.0 · ★ 8k · 95 here

Trail of Bits skills for security research, vulnerability detection, and audit workflows

95 skills: see [the full list](dev-workflow--trailofbits-skills.md).

## gstack

[garrytan/gstack](https://github.com/garrytan/gstack) · MIT · ★ 138.2k · 61 here, 1 linked

Use Garry Tan's exact Claude Code setup: 23 opinionated tools that serve as CEO, Designer, Eng Manager, Release Manager, Doc Engineer, and QA

62 skills: see [the full list](dev-workflow--gstack.md).

## ZCode

[zai-org/ZCode](https://github.com/zai-org/ZCode) · Apache-2.0 · ★ 8.4k · 51 here

Z.ai's coding agent harness. Powerful, intelligent, extensible.

| Skill | What it does |
|---|---|
| [agent-browser](../skills/dev-workflow/ZCode/agent-browser/) | Browser automation CLI for AI agents. Use when the user needs to interact with websites, including navigating pages, filling forms, clicking buttons, taking screenshots… |
| [ai-elements](../skills/dev-workflow/ZCode/ai-elements/) | Build AI chat interfaces using ai-elements components — conversations, messages, tool displays, prompt inputs, and more. Use when the user wants to build a chatbot, AI… |
| [android-dev](../skills/dev-workflow/ZCode/android-dev/) | Build, run, inspect, and lightly automate Android apps with the android-emulator MCP tools. |
| [architecture-governance](../skills/dev-workflow/ZCode/architecture-governance/) | Check ZCode module and layer boundaries for code changes. Generate bounded context for cross-module or ownership changes; skip documentation-only work. |
| [brainstorming](../skills/dev-workflow/ZCode/brainstorming/) | You MUST use this before any creative work - creating features, building components, adding functionality, or modifying behavior. Explores user intent, requirements and… |
| [computer-use](../skills/dev-workflow/ZCode/computer-use/) | Use when a task needs a native desktop app's own UI or the OS. For anything inside a web page, use Browser Use. Main agent only. |
| [control-browser](../skills/dev-workflow/ZCode/control-browser/) | Use when opening, navigating, inspecting, testing, clicking, typing, filling, screenshotting, or verifying web pages and local HTTP targets (localhost, 127.0.0.1, ::1)… |
| [dep-refs](../skills/dev-workflow/ZCode/dep-refs/) | Use when the agent needs to inspect TypeScript export references in the z-code workspace, list exports from a file, verify whether an export is unused before deletion… |
| [diagnosing-commands](../skills/dev-workflow/ZCode/diagnosing-commands/) | Use to diagnose and fix ZCode custom slash-command (/command) configuration problems in the ZCode client. Applies when a command is missing, is overridden by a… |
| [diagnosing-hooks](../skills/dev-workflow/ZCode/diagnosing-hooks/) | Use to diagnose and fix ZCode hook configuration problems in the ZCode client. Applies when a hook does not trigger, an event name is wrong, a matcher does not match a… |
| [diagnosing-mcp](../skills/dev-workflow/ZCode/diagnosing-mcp/) | Use to diagnose and fix ZCode MCP (Model Context Protocol) server configuration problems in the ZCode client. Applies when an MCP server will not connect, its tools… |
| [diagnosing-plugins](../skills/dev-workflow/ZCode/diagnosing-plugins/) | Use to diagnose and fix ZCode plugin and marketplace problems in the ZCode client. Applies when a plugin is not listed, adding a marketplace or installing a plugin… |
| [diagnosing-skills](../skills/dev-workflow/ZCode/diagnosing-skills/) | Use to diagnose and fix ZCode skill configuration problems in the ZCode client. Applies when a skill is not discovered, is installed but does not trigger automatically… |
| [dispatching-parallel-agents](../skills/dev-workflow/ZCode/dispatching-parallel-agents/) | Use when facing 2+ independent tasks that can be worked on without shared state or sequential dependencies |
| [docx](../skills/dev-workflow/ZCode/docx/) | Complete DOCX document creation, editing, and analysis capabilities with support for revisions, comments, formatting preservation, and text extraction. Also handles Word… |
| [docx-viewer](../skills/dev-workflow/ZCode/docx-viewer/) | View and discuss Word (.docx) files with the user in the Documents side panel. Use when the user wants to open, read, review or ask about a Word document in the… |
| [dogfood](../skills/dev-workflow/ZCode/dogfood/) | Systematically explore and test a web application to find bugs, UX issues, and other problems. Use when asked to "dogfood", "QA", "exploratory test", "find issues", "bug… |
| [dynamic-workflows](../skills/dev-workflow/ZCode/dynamic-workflows/) | Use when writing, debugging, or resubmitting a dynamic-workflow script for the CreateWorkflow tool: choosing subagent topology, typing subagent results, fanning out over… |
| [e2e-case-lifecycle](../skills/dev-workflow/ZCode/e2e-case-lifecycle/) | Plan, maintain, replay, and promote ZCode desktop E2E cases and their fixtures, coverage matrices, and CI admission evidence. |
| [electron](../skills/dev-workflow/ZCode/electron/) | Automate Electron desktop apps (VS Code, Slack, Discord, Figma, Notion, Spotify, etc.) using agent-browser via Chrome DevTools Protocol. Use when the user needs to… |
| [executing-plans](../skills/dev-workflow/ZCode/executing-plans/) | Use when you have a written implementation plan to execute in a separate session with review checkpoints |
| [feature-boundary-planner](../skills/dev-workflow/ZCode/feature-boundary-planner/) | Use when the agent needs to discover the blast radius of a ZCode feature or behavior change, answer "if I change X what other features or UI surfaces should I inspect?"… |
| [finishing-a-development-branch](../skills/dev-workflow/ZCode/finishing-a-development-branch/) | Use when implementation is complete, all tests pass, and you need to decide how to integrate the work - guides completion of development work by presenting structured… |
| [ios-dev](../skills/dev-workflow/ZCode/ios-dev/) | Build, run, inspect, and lightly automate iOS simulator apps with the ios-simulator MCP tools. |
| [opentui](../skills/dev-workflow/ZCode/opentui/) | Build terminal UIs with OpenTUI. Covers the core API, native audio, keymaps, React and Solid bindings, components, layout, keyboard input, plugins, and testing. |
| [pdf](../skills/dev-workflow/ZCode/pdf/) | Professional PDF toolkit covering four production workflows: reports, creative visuals, academic LaTeX, and existing PDF processing. Routes automatically by document… |
| [pdf-viewer](../skills/dev-workflow/ZCode/pdf-viewer/) | View and discuss PDF files with the user in the PDF side panel. Use when the user wants to open, read, review or ask about a PDF in the workspace, refers to something… |
| [plugin-creator](../skills/dev-workflow/ZCode/plugin-creator/) | Create or update ZCode plugin source and a local test marketplace, then guide the user to add, install, update and try it in the app. Use for new plugins or changes to… |
| [pptx](../skills/dev-workflow/ZCode/pptx/) | Use this skill any time a presentation file is the primary input or output. Covers: creating new .pptx decks from scratch or from an outline/document (pptxgenjs /… |
| [pptx-viewer](../skills/dev-workflow/ZCode/pptx-viewer/) | View and discuss PowerPoint (.pptx) decks with the user in the Presentations side panel. Use when the user wants to open, review or ask about a deck in the workspace… |
| [receiving-code-review](../skills/dev-workflow/ZCode/receiving-code-review/) | Use when receiving code review feedback, before implementing suggestions, especially if feedback seems unclear or technically questionable - requires technical rigor and… |
| [requesting-code-review](../skills/dev-workflow/ZCode/requesting-code-review/) | Use when completing tasks, implementing major features, or before merging to verify work meets requirements |
| [restore-legacy-sessions](../skills/dev-workflow/ZCode/restore-legacy-sessions/) | Use when ZCode needs to inspect, plan, or execute restoration of old ACP-era ZCode sessions from ~/.zcode/v2/sessions into the new ZCode task/session stores. Trigger… |
| [session-management](../skills/dev-workflow/ZCode/session-management/) | 修改 ZCode 会话管理（左侧任务列表、tasks-index.sqlite、sessions-index、CLI session store、标题/状态/置顶/归档/未读/删除、虚拟项目与 roots、workspace 身份、相关 migration）之前必读。它把 2026-09… |
| [skill-creator](../skills/dev-workflow/ZCode/skill-creator/) | Create new skills, edit existing skills, and iterate wording. Use when writing SKILL.md from scratch, improving existing skills, turning repeated workflows into reusable… |
| [subagent-driven-development](../skills/dev-workflow/ZCode/subagent-driven-development/) | Use when executing implementation plans with independent tasks in the current session |
| [systematic-debugging](../skills/dev-workflow/ZCode/systematic-debugging/) | Use when encountering any bug, test failure, or unexpected behavior, before proposing fixes |
| [test-driven-development](../skills/dev-workflow/ZCode/test-driven-development/) | Use when implementing any feature or bugfix, before writing implementation code |
| [using-git-worktrees](../skills/dev-workflow/ZCode/using-git-worktrees/) | Use when starting feature work that needs isolation from current workspace or before executing implementation plans - ensures an isolated workspace exists via native… |
| [using-superpowers](../skills/dev-workflow/ZCode/using-superpowers/) | Use when starting any conversation - establishes how to find and use skills, requiring Skill tool invocation before ANY response including clarifying questions |
| [vercel-react-best-practices](../skills/dev-workflow/ZCode/vercel-react-best-practices/) | React and Next.js performance optimization guidelines from Vercel Engineering. This skill should be used when writing, reviewing, or refactoring React/Next.js code to… |
| [vercel-react-view-transitions](../skills/dev-workflow/ZCode/vercel-react-view-transitions/) | Guide for implementing smooth, native-feeling animations using React's View Transition API (`&lt;ViewTransition>` component, `addTransitionType`, and CSS view transition… |
| [verification-before-completion](../skills/dev-workflow/ZCode/verification-before-completion/) | Use when about to claim work is complete, fixed, or passing, before committing or creating PRs - requires running verification commands and confirming output before… |
| [visualize](../skills/dev-workflow/ZCode/visualize/) | Create visualizations and interactive tools directly in conversation. Proactively use to show how something works; explore 'what happens when', 'what changes', or 'help… |
| [web-gui-tester](../skills/dev-workflow/ZCode/web-gui-tester/) | Use the browser automation tooling available in the session to test web frontends interactively in a purely GUI-based, black-box manner: simulate real user clicks, text… |
| [writing-plans](../skills/dev-workflow/ZCode/writing-plans/) | Use when you have a spec or requirements for a multi-step task, before touching code |
| [writing-skills](../skills/dev-workflow/ZCode/writing-skills/) | Use when creating new skills, editing existing skills, or verifying skills work before deployment |
| [xlsx](../skills/dev-workflow/ZCode/xlsx/) | Use this skill any time a spreadsheet file is the primary input or output. This means any task where the user wants to: open, read, edit, or fix an existing .xlsx… |
| [xlsx-viewer](../skills/dev-workflow/ZCode/xlsx-viewer/) | View and discuss Excel (.xlsx) workbooks with the user in the Spreadsheets side panel. Use when the user wants to open, look through or ask about a workbook in the… |
| [zcode-configuration-guide](../skills/dev-workflow/ZCode/zcode-configuration-guide/) | Use when configuring ZCode's extension resources (MCP servers, slash commands, skills, hooks, and plugins) or instruction files such as AGENTS.md in the ZCode client… |
| [zcode-large-task-fixture](../skills/dev-workflow/ZCode/zcode-large-task-fixture/) | Generate, verify, or remove large synthetic ZCode task fixtures in local ~/.zcode persistence for UI/session performance testing. Use when testing big conversation/task… |

## obsidian-wiki

[Ar9av/obsidian-wiki](https://github.com/Ar9av/obsidian-wiki) · MIT · ★ 3.6k · 39 here

Framework for AI agents to build and maintain a digital brain through Obsidian wiki \| Memory System for Agents

| Skill | What it does |
|---|---|
| [claude-history-ingest](../skills/dev-workflow/obsidian-wiki/claude-history-ingest/) | Ingest Claude Code conversation/session history into Obsidian as distilled knowledge. Use for importing or mining past Claude sessions, .claude data, project/session… |
| [code-understand](../skills/dev-workflow/obsidian-wiki/code-understand/) | Map the load-bearing files, symbols, callers, and dependencies of an unfamiliar codebase before making changes. Use for architecture orientation, impact analysis… |
| [codex-history-ingest](../skills/dev-workflow/obsidian-wiki/codex-history-ingest/) | Ingest Codex CLI conversation/session history into Obsidian as distilled knowledge. Use for importing or mining ~/.codex sessions, rollout files, indexes, or transcript… |
| [copilot-history-ingest](../skills/dev-workflow/obsidian-wiki/copilot-history-ingest/) | Ingest GitHub Copilot CLI/session history into Obsidian as distilled knowledge. Use for importing or mining Copilot history; not for general Copilot help, simple session… |
| [cross-linker](../skills/dev-workflow/obsidian-wiki/cross-linker/) | Find and add missing cross-references between wiki pages. Use when pages are disconnected or after large ingestion. This modifies pages to add links; use wiki-lint for… |
| [daily-update](../skills/dev-workflow/obsidian-wiki/daily-update/) | Run or configure the daily wiki maintenance cycle: check source freshness, refresh the index and hot.md, and manage its scheduled 9 AM launchd/systemd/cron reminder. Use… |
| [graph-colorize](../skills/dev-workflow/obsidian-wiki/graph-colorize/) | Configure Obsidian graph colors by tag, folder, category, or visibility by updating .obsidian/graph.json. Use for graph colorization; preserve other graph settings and… |
| [hermes-history-ingest](../skills/dev-workflow/obsidian-wiki/hermes-history-ingest/) | Ingest Hermes agent history into Obsidian as distilled knowledge. Use for importing or mining ~/.hermes sessions, memories, or logs; use wiki-agent for targeted… |
| [impl-validator](../skills/dev-workflow/obsidian-wiki/impl-validator/) | Independently check whether an implementation matches its stated goal and return PASS/WARN/FAIL with actionable issues. Use for second-opinion validation of an… |
| [llm-wiki](../skills/dev-workflow/obsidian-wiki/llm-wiki/) | Explain and apply the foundational LLM Wiki architecture and knowledge-management strategy. Use for setup, architecture, schema, or organization decisions; operational… |
| [memory-bridge](../skills/dev-workflow/obsidian-wiki/memory-bridge/) | Browse or compare wiki knowledge by originating AI tool. Use for cross-tool memory questions, tool-specific knowledge, or gap/diff analysis between Codex, Claude… |
| [obsidian-layout-adjustment](../skills/dev-workflow/obsidian-wiki/obsidian-layout-adjustment/) | Adjust the user's Obsidian visual layout with CSS snippets. Use for restyling tabs, sidebars, note surfaces, properties, backlinks, graph or file-explorer UI, or… |
| [openclaw-history-ingest](../skills/dev-workflow/obsidian-wiki/openclaw-history-ingest/) | Ingest OpenClaw session/history data into Obsidian as distilled knowledge. Use for importing or mining ~/.openclaw sessions, memory files, or logs; use wiki-agent for… |
| [pi-history-ingest](../skills/dev-workflow/obsidian-wiki/pi-history-ingest/) | Ingest Pi coding-agent session history into Obsidian as distilled knowledge. Use for importing or mining ~/.pi/agent/sessions or Pi conversation logs; use wiki-agent for… |
| [session-brain](../skills/dev-workflow/obsidian-wiki/session-brain/) | Build or refresh a browser-viewable topic graph over Claude session history using local clustering. Use for mapping or clustering sessions, recent or stale topic… |
| [session-search](../skills/dev-workflow/obsidian-wiki/session-search/) | Search the session-brain graph for a past agent session by topic and load the winning transcript into the current conversation. Use for finding which session handled X… |
| [tag-taxonomy](../skills/dev-workflow/obsidian-wiki/tag-taxonomy/) | Apply and maintain the wiki's controlled tag vocabulary. Use for choosing, normalizing, auditing, or extending tags when creating or updating wiki pages; consult the… |
| [vault-skill-factory](../skills/dev-workflow/obsidian-wiki/vault-skill-factory/) | Create a reviewable Agent Skill package from mature curated wiki pages. Use when turning verified vault knowledge into a reusable skill. Reads the vault and writes only… |
| [wiki-agent](../skills/dev-workflow/obsidian-wiki/wiki-agent/) | Search one AI agent's raw history for a specific topic, ingest only matching sessions, and return a synthesized answer. Use for targeted cross-agent recall; use… |
| [wiki-capture](../skills/dev-workflow/obsidian-wiki/wiki-capture/) | Turn the current conversation or finding into a structured permanent wiki note. Use for save/capture/preserve requests; QUICK MODE writes a fast _raw/ note. Supports… |
| [wiki-context-pack](../skills/dev-workflow/obsidian-wiki/wiki-context-pack/) | Produce a token-bounded, citation-ready context slice from an existing Obsidian vault for a downstream agent or task. Use for "/wiki-context-pack", "use my vault as… |
| [wiki-dashboard](../skills/dev-workflow/obsidian-wiki/wiki-dashboard/) | Create dynamic, queryable Obsidian dashboard views using Bases or Dataview. Use for auto-updating tables, indexes, or structured views of vault content; not for ordinary… |
| [wiki-dedup](../skills/dev-workflow/obsidian-wiki/wiki-dedup/) | Detect and merge wiki pages representing the same concept under different names. Use for page-identity deduplication and consolidation. Destructive merges require… |
| [wiki-digest](../skills/dev-workflow/obsidian-wiki/wiki-digest/) | Produce a day/week/month knowledge digest summarizing what was learned, updated, and connected in the wiki. Use for readable recent-learning summaries; wiki-status… |
| [wiki-export](../skills/dev-workflow/obsidian-wiki/wiki-export/) | Export the Obsidian wiki graph to JSON, GraphML, Neo4j Cypher, Postgres/SQL, HTML, or OKF bundles. Use when transferring or visualizing wiki data in external tools… |
| [wiki-history-ingest](../skills/dev-workflow/obsidian-wiki/wiki-history-ingest/) | Route generic agent-history ingestion requests to the appropriate specialized history-ingest skill. Use when the user asks to ingest AI-agent history without directly… |
| [wiki-import](../skills/dev-workflow/obsidian-wiki/wiki-import/) | Import a wiki graph into the current vault from graph.json or an OKF/markdown bundle. Use for transferring previously exported wiki content between vaults; pair with… |
| [wiki-ingest](../skills/dev-workflow/obsidian-wiki/wiki-ingest/) | Ingest new documents, raw text, folders, or URLs into the Obsidian wiki as distilled, linked knowledge. Use for general wiki ingestion when no more specific ingest skill… |
| [wiki-lint](../skills/dev-workflow/obsidian-wiki/wiki-lint/) | Audit wiki health: broken links, orphans, contradictions, stale content, lifecycle and tag issues. Use for maintenance or health checks. Default is report-only; use… |
| [wiki-narrate](../skills/dev-workflow/obsidian-wiki/wiki-narrate/) | Turn a wiki topic into a cited Markdown briefing, plain-language explanation, or progressive lecture. Use this skill for topic-based briefing, explanation, and lecture… |
| [wiki-query](../skills/dev-workflow/obsidian-wiki/wiki-query/) | Search and synthesize answers from the compiled Obsidian wiki, including cited and multi-hop answers. Use for questions about existing wiki knowledge or fast index-only… |
| [wiki-rebuild](../skills/dev-workflow/obsidian-wiki/wiki-rebuild/) | Archive and rebuild wiki knowledge from source, or restore a prior archive. Use for full restart/recovery when incremental repair is inappropriate; this is broader and… |
| [wiki-research](../skills/dev-workflow/obsidian-wiki/wiki-research/) | Perform multi-round web research on a topic, synthesize the findings, and file structured results into the Obsidian wiki. Use for comprehensive web-sourced research… |
| [wiki-setup](../skills/dev-workflow/obsidian-wiki/wiki-setup/) | Initialize or repair an Obsidian wiki vault's required structure and configuration. Use for new-vault setup, .env/config creation, reconfiguration, or broken setup… |
| [wiki-stage-commit](../skills/dev-workflow/obsidian-wiki/wiki-stage-commit/) | Review staged wiki writes and promote accepted pages to final locations when WIKI_STAGED_WRITES is enabled. Use for staging approval/commit; rejected pages return to… |
| [wiki-status](../skills/dev-workflow/obsidian-wiki/wiki-status/) | Report wiki ingestion/completeness state, pending source delta, structural insights, or maintenance equilibrium. Use for remaining-work/status questions, hubs and… |
| [wiki-switch](../skills/dev-workflow/obsidian-wiki/wiki-switch/) | List, create, or switch named Obsidian wiki vault profiles under the global config directory. Use when changing the active vault, checking which vault is active, or… |
| [wiki-synthesize](../skills/dev-workflow/obsidian-wiki/wiki-synthesize/) | Find recurring concept combinations across the wiki that lack an explicit synthesis page, then create cross-cutting synthesis pages. Use for knowledge synthesis after… |
| [wiki-update](../skills/dev-workflow/obsidian-wiki/wiki-update/) | Sync knowledge from the current project into the Obsidian wiki. Use when work already in the current project should be distilled into the vault; named-vault routing… |

## mattpocock-skills

[mattpocock/skills](https://github.com/mattpocock/skills) · MIT · ★ 306.5k · 38 here

Skills for Real Engineers. Straight from my .agents directory.

| Skill | What it does |
|---|---|
| [ask-matt](../skills/dev-workflow/mattpocock-skills/ask-matt/) | Ask which skill or flow fits your situation. A router over the skills in this repo. |
| [chief-of-staff](../skills/dev-workflow/mattpocock-skills/chief-of-staff/) | Pursue a long-running goal in a single session by co-ordinating subagents. |
| [claude-handoff](../skills/dev-workflow/mattpocock-skills/claude-handoff/) | Hand the current conversation off to a fresh background agent that picks up the work immediately. |
| [code-review](../skills/dev-workflow/mattpocock-skills/code-review/) | Review the changes since a fixed point (commit, branch, tag, or merge-base) along two axes: Standards (does the code follow this repo's documented coding standards?) and… |
| [codebase-design](../skills/dev-workflow/mattpocock-skills/codebase-design/) | Shared vocabulary for designing deep modules. Use when the user wants to design or improve a module's interface, find deepening opportunities, decide where a seam goes… |
| [diagnosing-bugs](../skills/dev-workflow/mattpocock-skills/diagnosing-bugs/) | Diagnosis loop for hard bugs and performance regressions. Use when the user says "diagnose"/"debug this", or reports something broken/throwing/failing/slow. |
| [domain-modeling](../skills/dev-workflow/mattpocock-skills/domain-modeling/) | Build and sharpen a project's domain model. Use when discussing codebase terminology, writing or editing a GLOSSARY.md, or recording or editing an ADR. |
| [git-guardrails-claude-code](../skills/dev-workflow/mattpocock-skills/git-guardrails-claude-code/) | Set up Claude Code hooks to block dangerous git commands (push, reset --hard, clean, branch -D, etc.) before they execute. Use when user wants to prevent destructive git… |
| [grill-me](../skills/dev-workflow/mattpocock-skills/grill-me/) | A relentless interview to sharpen a plan or design. |
| [grill-with-docs](../skills/dev-workflow/mattpocock-skills/grill-with-docs/) | A relentless interview to sharpen a plan or design, which also creates docs (ADR's and glossary) as we go. |
| [grilling](../skills/dev-workflow/mattpocock-skills/grilling/) | Grill the user relentlessly about a plan, decision, or idea. Use when the user wants to stress-test their thinking, or uses any 'grill' trigger phrases. |
| [handoff](../skills/dev-workflow/mattpocock-skills/handoff/) | Compact the current conversation into a handoff document for another agent to pick up. |
| [implement](../skills/dev-workflow/mattpocock-skills/implement/) | Implement a piece of work based on a spec or set of tickets. |
| [implement-spec](../skills/dev-workflow/mattpocock-skills/implement-spec/) | Implement the result of /to-spec and /to-tickets in code. |
| [improve-codebase-architecture](../skills/dev-workflow/mattpocock-skills/improve-codebase-architecture/) | Scan a codebase for deepening opportunities, present them as a visual HTML report, then grill through whichever one you pick. |
| [loop-me](../skills/dev-workflow/mattpocock-skills/loop-me/) | Grill me about specs for the workflows I want to build, within this workspace. |
| [migrate-to-shoehorn](../skills/dev-workflow/mattpocock-skills/migrate-to-shoehorn/) | Migrate test files from `as` type assertions to @total-typescript/shoehorn. Use when user mentions shoehorn, wants to replace `as` in tests, or needs partial test data. |
| [pr](../skills/dev-workflow/mattpocock-skills/pr/) | Use when writing a PR body. |
| [prototype](../skills/dev-workflow/mattpocock-skills/prototype/) | Build a throwaway prototype to answer a design question. Use when the user wants to sanity-check whether a state model or logic feels right, or explore what a UI should… |
| [research](../skills/dev-workflow/mattpocock-skills/research/) | Investigate a question against high-trust primary sources and capture the findings as a Markdown file in the repo. Use when the user wants a topic researched, docs or… |
| [retro](../skills/dev-workflow/mattpocock-skills/retro/) | Conduct a retrospective on a coding session. |
| [scaffold-exercises](../skills/dev-workflow/mattpocock-skills/scaffold-exercises/) | Create exercise directory structures with sections, problems, solutions, and explainers that pass linting. Use when user wants to scaffold exercises, create exercise… |
| [setup-matt-pocock-skills](../skills/dev-workflow/mattpocock-skills/setup-matt-pocock-skills/) | Configure this repo for the engineering skills: set up its issue tracker, triage label vocabulary, and domain doc layout. Run once before first use of the other… |
| [setup-pre-commit](../skills/dev-workflow/mattpocock-skills/setup-pre-commit/) | Set up Husky pre-commit hooks with lint-staged (Prettier), type checking, and tests in the current repo. Use when user wants to add pre-commit hooks, set up Husky… |
| [setup-ts-deep-modules](../skills/dev-workflow/mattpocock-skills/setup-ts-deep-modules/) | Wire dependency-cruiser into a TypeScript repo so each package is a deep module, with implementation hidden in subfolders and reachable only through its entry-point… |
| [tdd](../skills/dev-workflow/mattpocock-skills/tdd/) | Test-driven development. Use when the user wants to build features or fix bugs test-first, mentions "red-green-refactor", or wants integration tests. |
| [teach](../skills/dev-workflow/mattpocock-skills/teach/) | Teach the user a new skill or concept, within this workspace. |
| [to-questionnaire](../skills/dev-workflow/mattpocock-skills/to-questionnaire/) | Turn a decision you can't fully answer into a questionnaire for someone else to fill in. |
| [to-spec](../skills/dev-workflow/mattpocock-skills/to-spec/) | Turn the current conversation into a spec and publish it to the project issue tracker: no interview, just synthesis of what you've already discussed. |
| [to-tickets](../skills/dev-workflow/mattpocock-skills/to-tickets/) | Break a plan, spec, or the current conversation into a set of tracer-bullet tickets, each declaring its blocking edges, published to the configured tracker (edges as… |
| [triage](../skills/dev-workflow/mattpocock-skills/triage/) | Move issues and external PRs through a state machine of triage roles, categorise, verify, grill if needed, and write agent-ready briefs. |
| [wait-what](../skills/dev-workflow/mattpocock-skills/wait-what/) | Stop. That last message did not land: re-pitch it. |
| [wayfinder](../skills/dev-workflow/mattpocock-skills/wayfinder/) | Plan a huge chunk of work (more than one agent session can hold) as a shared map of decision tickets on your issue tracker, and resolve them one at a time until the way… |
| [wizard](../skills/dev-workflow/mattpocock-skills/wizard/) | Generate an interactive bash wizard that walks a human through steps only they can perform. Use when provisioning infrastructure, setting up credentials or CI secrets… |
| [writing-beats](../skills/dev-workflow/mattpocock-skills/writing-beats/) | Writing, exploit; assemble raw material into a journey of beats, grounding each term before a beat leans on it. |
| [writing-for-agents](../skills/dev-workflow/mattpocock-skills/writing-for-agents/) | Writing documents for agents. Use when creating or editing skills, or modifying AGENTS.md or CLAUDE.md. |
| [writing-fragments](../skills/dev-workflow/mattpocock-skills/writing-fragments/) | Writing, explore: mine raw fragments, no structure yet. |
| [writing-shape](../skills/dev-workflow/mattpocock-skills/writing-shape/) | Writing, exploit: shape raw material into an article, paragraph by paragraph. |

## claude-mem

[thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) · Apache-2.0 · ★ 104.6k · 32 here

Persistent Context Across Sessions for Every Agent – Captures everything your agent does during sessions, compresses it with AI, and injects relevant context back into future sessions. Works with Claude Code, OpenClaw, Codex, Gemini, Hermes, Copilot, OpenCode + More

| Skill | What it does |
|---|---|
| [Agent Cost Report](../skills/dev-workflow/claude-mem/agent-cost-report/) | Believable agent cost report for any period, default the last 7 full days PT, not counting today. Measured tokens from Claude Code transcripts priced at OpenRouter list… |
| [babysit](../skills/dev-workflow/claude-mem/babysit/) | Watch a pull request or review cycle until it is ready to merge. Use when asked to babysit, monitor, or keep checking PR comments, reviews, and CI until all actionable… |
| [build-and-release](../skills/dev-workflow/claude-mem/build-and-release/) | Fully automate building and releasing a coding task. |
| [ccs-align](../skills/dev-workflow/claude-mem/ccs-align/) | Run the CCS Align seat's hourly breathing cycle — prove the local claude-mem worker is healthy, pull needle observations through search → timeline → get_observations… |
| [childhood](../skills/dev-workflow/claude-mem/childhood/) | Babysit a shipped release after merge, publication, or deployment. Verify published packages, production behavior, installed plugins, and late CI or user reports until… |
| [claude-mem-install](../skills/dev-workflow/claude-mem/claude-mem-install/) | Use this when setting up claude-mem on Cursor: local or remote worker, local host-login observer or remote cmem.ai inference. |
| [cloud-sync](../skills/dev-workflow/claude-mem/cloud-sync/) | Set up or check claude-mem cloud sync with cmem.ai Pro. Use when the user says "set up cloud sync", "sync my memories", "cmem pro", "cloud backup", "sync status", or… |
| [design-is](../skills/dev-workflow/claude-mem/design-is/) | Audit a design against Dieter Rams' ten "Good design is..." principles, then hand off a /make-plan prompt for one of three outcomes — new design, refine design, or… |
| [do](../skills/dev-workflow/claude-mem/openclaw/skills/do/) | — |
| [handoff](../skills/dev-workflow/claude-mem/handoff/) | Generate a HANDOFF.md that captures goal, current state, files touched, failed attempts, and next steps — so a fresh Claude session can continue exactly where this one… |
| [host-observer](../skills/dev-workflow/claude-mem/host-observer/) | Use this when fulfilling claude-mem observer jobs on Grok Bot: reply only skip_summary or one full observation XML, never prose. |
| [how-it-works](../skills/dev-workflow/claude-mem/how-it-works/) | Explain how claude-mem captures observations, when memory injection kicks in, and where data lives. Use when the user asks "how does claude-mem work?" or "what is this… |
| [knowledge-agent](../skills/dev-workflow/claude-mem/knowledge-agent/) | Build and query AI-powered knowledge bases from claude-mem observations. Use when users want to create focused "brains" from their observation history, ask questions… |
| [learn-codebase](../skills/dev-workflow/claude-mem/learn-codebase/) | Prime a codebase by reading every source file in full. Use when starting work on a new or unfamiliar project, or when the user asks to "learn the codebase", "read the… |
| [make-plan](../skills/dev-workflow/claude-mem/openclaw/skills/make-plan/) | — |
| [mem-search](../skills/dev-workflow/claude-mem/mem-search/) | Use this when the user asks to search memory, "did we already solve this?", "how did we do X last time?", or wants work from previous sessions. |
| [mem-setup](../skills/dev-workflow/claude-mem/mem-setup/) | This skill should be used when the user asks to "set up claude-mem", "pair claude-mem", "connect cmem", "add my cmem key", "set up cloud sync in Cowork", or provides… |
| [mode-creator](../skills/dev-workflow/claude-mem/mode-creator/) | Interactively create, install, activate, and verify custom claude-mem modes, including domain-specific observation types, concept tags, optional Telegram alerts, bot… |
| [oh-my-issues](../skills/dev-workflow/claude-mem/oh-my-issues/) | Cluster a GitHub issue backlog by root cause into a small set of plan-master issues, redirect children with a standardized comment, and bundle architectural-fix PRs that… |
| [openclaw](../skills/dev-workflow/claude-mem/openclaw/) | — |
| [owner-goals](../skills/dev-workflow/claude-mem/owner-goals/) | Map what the owner wants from the prompts they typed themselves (prompts an agent wrote are left out), then put their top priorities and open asks, each with dated… |
| [pathfinder](../skills/dev-workflow/claude-mem/pathfinder/) | Map a codebase into feature-grouped flowcharts, identify duplicated concerns across features, and propose a unified architecture. Use when asked to "find the ideal… |
| [release](../skills/dev-workflow/claude-mem/release/) | Fully automate a release with version-bump and childhood. |
| [request-progress](../skills/dev-workflow/claude-mem/request-progress/) | Group recent conversations into overall requests, review each one's progress from memory, link each to the owner goals it serves, and write the build story, so My Work… |
| [screenpipe](../skills/dev-workflow/claude-mem/screenpipe/) | Search screen and audio history recorded by Screenpipe and optionally save selected context into claude-mem. Use when the user asks to recall desktop activity, a… |
| [smart-explore](../skills/dev-workflow/claude-mem/smart-explore/) | Token-optimized structural code search using tree-sitter AST parsing. Use instead of reading full files when you need to understand code structure, find functions, or… |
| [standup](../skills/dev-workflow/claude-mem/standup/) | Facilitate a read-only standup across git worktrees, branches, or PRs to compare changes and produce one consolidation plan. |
| [timeline-report](../skills/dev-workflow/claude-mem/timeline-report/) | Generate a "Journey Into [Project]" narrative report analyzing a project's entire development history from claude-mem's timeline. Use when asked for a timeline report… |
| [version-bump](../skills/dev-workflow/claude-mem/version-bump/) | Automated semantic versioning and release workflow for Claude Code plugins. Handles version increments across package.json, marketplace.json, plugin.json manifests… |
| [weekly-digests](../skills/dev-workflow/claude-mem/weekly-digests/) | Generate a serial week-by-week narrative digest of a project's full claude-mem timeline. Splits the timeline into per-ISO-week files, then runs one consecutive subagent… |
| [what-the](../skills/dev-workflow/claude-mem/what-the/) | What the? Use when the user wants a plain-English breakdown of something technical — the who, what, where, why, and when. |
| [wowerpoint](../skills/dev-workflow/claude-mem/wowerpoint/) | Turn one document into a kawaii NotebookLM slide deck. Use for "wowerpoint this", "make a deck about &lt;file>", "turn this report into slides", or any request to render… |

## caveman

[JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) · Apache-2.0+MIT · ★ 116.1k · 22 here

🪨 why use many token when few token do trick. Viral skill + proxy for coding agents that cuts 65% of tokens by talking like a caveman.

| Skill | What it does |
|---|---|
| [cavecrew](../skills/dev-workflow/caveman/cavecrew/) | When to delegate to `cavecrew-investigator` (locate code), `cavecrew-builder` (1-2 file edit) or `cavecrew-reviewer` (diff review) instead of working inline or using… |
| [caveman](../skills/dev-workflow/caveman/caveman/) | Terse caveman voice: answer first, fluff gone, every technical fact kept. Use for /caveman, "caveman mode", "talk like caveman", "be brief", "less tokens". Stays on… |
| [caveman-commit](../skills/dev-workflow/caveman/caveman-commit/) | Write a Conventional Commits message compressed to intent only. Use for "write a commit", "commit message", /commit or /caveman-commit. |
| [caveman-compress](../skills/dev-workflow/caveman/caveman-compress/) | Compress a memory file such as CLAUDE.md or a todo list into caveman format to save input tokens, keeping a readable backup. Sends the file's text to the configured… |
| [caveman-discover](../skills/dev-workflow/caveman/caveman-discover/) | Find and label every LLM workflow in the repository so Caveman Cloud groups spend by workflow instead of one bucket. Use for "discover workflows" or breaking LLM spend… |
| [caveman-evidence-review](../skills/dev-workflow/caveman/caveman-evidence-review/) | Read-only review of Caveman Cloud evidence: cost, Cave Score, workflows, traces, latency, errors, routing, savings. Use when asked what Caveman found or where LLM spend… |
| [caveman-explore](../skills/dev-workflow/caveman/caveman-explore/) | Read-only repository explorer for cold-start orientation, broad cross-file localization, or when a direct search failed. Skip it when the exact file or symbol is already… |
| [caveman-help](../skills/dev-workflow/caveman/caveman-help/) | Quick-reference card for the three caveman skills and their commands. Trigger: /caveman-help or "caveman help". |
| [caveman-learn](../skills/dev-workflow/caveman/caveman-learn/) | Act on a Caveman learn report - review the ranked token sinks, apply cost-lowering fixes with per-edit consent, and report what those fixes returned. Use when asked to… |
| [caveman-manage](../skills/dev-workflow/caveman/caveman-manage/) | Inspect Caveman Cloud's experiment lifecycle and block unsafe execution. Use when asked to start, approve, cancel, promote or roll back a Caveman experiment. |
| [caveman-optimize](../skills/dev-workflow/caveman/caveman-optimize/) | Turn a Caveman optimization observation into an operator-chosen candidate with a paired baseline evaluation. Use when asked to inspect or evaluate a Caveman optimization… |
| [caveman-review](../skills/dev-workflow/caveman/caveman-review/) | Compressed code review - one line per finding with location, problem and fix. Use for /caveman-review, "review this PR", or "review the diff". |
| [caveman-setup](../skills/dev-workflow/caveman/caveman-setup/) | Wire a repository through the Caveman Cloud gateway so every LLM request is measured, with no behavior change. Use for "set up caveman" or adding LLM spend observability. |
| [caveman-stats](../skills/dev-workflow/caveman/caveman-stats/) | Show recorded output and cache-read token usage and mode attribution for the current Claude Code session, or locate the host's native usage report. Trigger… |
| [investigate-first](../skills/dev-workflow/caveman/investigate-first/) | Diagnose ambiguous failures before editing. Use for unknown causes, intermittent behavior, performance regressions, or investigations needing evidence-ranked hypotheses. |
| [lean-build](../skills/dev-workflow/caveman/lean-build/) | Build feature work with high overbuilding risk. Use for new behavior, product slices, or integrations where repository reuse, strict scope, and an explicit stop… |
| [megacave](../skills/dev-workflow/caveman/megacave/) | Caveman in Classical Chinese: 文言文 register, far fewer characters, technical terms verbatim. Invoke only with /megacave or /caveman wenyan. Stays on until "stop caveman"… |
| [migration](../skills/dev-workflow/caveman/migration/) | Implement reversible compatibility-safe transitions. Use for schema, data, API, protocol, configuration, or dependency migrations requiring rollback and preservation… |
| [safe-refactor](../skills/dev-workflow/caveman/safe-refactor/) | Restructure code while preserving behavior. Use for extraction, consolidation, ownership moves, or cleanup where verification must bracket structural edits. |
| [surgical-patch](../skills/dev-workflow/caveman/surgical-patch/) | Fix bugs and small behavior changes at the narrowest responsible layer. Use when regression proof, preserved surrounding behavior, and task-relevant tests matter. |
| [ultracave](../skills/dev-workflow/caveman/ultracave/) | Caveman at maximum compression: fragments, one word when one word is enough, each fact once. Invoke only with /ultracave or /caveman ultra. Stays on until "stop caveman"… |
| [verify-and-stop](../skills/dev-workflow/caveman/verify-and-stop/) | Prove existing work meets acceptance conditions without expanding scope. Use for validation-only tasks, completion checks, focused gate runs, and last-mile proof. |

## superpowers

[obra/superpowers](https://github.com/obra/superpowers) · MIT · ★ 308.4k · 15 here

An agentic skills framework & software development methodology that works.

| Skill | What it does |
|---|---|
| [brainstorming](../skills/dev-workflow/superpowers/brainstorming/) | You MUST use this before any creative work - creating features, building components, adding functionality, modifying behavior, or planning anything new, in software or… |
| [diagnosing-superpowers](../skills/dev-workflow/superpowers/diagnosing-superpowers/) | Use when a superpowers session went wrong and your human partner wants to know why — repeated work, ignored plans, stumbles, poor results, a skill that didn't fire, "it… |
| [dispatching-parallel-agents](../skills/dev-workflow/superpowers/dispatching-parallel-agents/) | Use when facing 2+ independent tasks that can be worked on without shared state or sequential dependencies |
| [executing-plans](../skills/dev-workflow/superpowers/executing-plans/) | Use when executing an implementation plan in the current session as the implementer yourself — your human partner chose inline execution, or no subagent tool is available |
| [finishing-a-development-branch](../skills/dev-workflow/superpowers/finishing-a-development-branch/) | Use when implementation is complete, all tests pass, and you need to decide how to integrate the work |
| [receiving-code-review](../skills/dev-workflow/superpowers/receiving-code-review/) | Use when receiving code review feedback, before implementing suggestions, especially if feedback seems unclear or technically questionable - requires technical rigor and… |
| [requesting-code-review](../skills/dev-workflow/superpowers/requesting-code-review/) | Use when completing tasks, implementing major features, or before merging to verify work meets requirements |
| [subagent-driven-development](../skills/dev-workflow/superpowers/subagent-driven-development/) | Use when executing implementation plans with independent tasks in the current session |
| [systematic-debugging](../skills/dev-workflow/superpowers/systematic-debugging/) | Use when encountering any bug, test failure, or unexpected behavior, before proposing fixes |
| [test-driven-development](../skills/dev-workflow/superpowers/test-driven-development/) | Use when implementing any feature or bugfix, before writing implementation code |
| [using-git-worktrees](../skills/dev-workflow/superpowers/using-git-worktrees/) | Use when starting feature work that needs isolation from current workspace or before executing implementation plans - ensures an isolated workspace exists via native… |
| [using-superpowers](../skills/dev-workflow/superpowers/using-superpowers/) | Use when starting any conversation - establishes how to find and use skills, requiring skill invocation before ANY response including clarifying questions |
| [verification-before-completion](../skills/dev-workflow/superpowers/verification-before-completion/) | Use when about to claim work is complete, fixed, or passing, before committing or creating PRs - requires running verification commands and confirming output before… |
| [writing-plans](../skills/dev-workflow/superpowers/writing-plans/) | Use when you have a spec or requirements for a multi-step task, before touching code |
| [writing-skills](../skills/dev-workflow/superpowers/writing-skills/) | Use when creating new skills, editing existing skills, or verifying skills work before deployment |

## plannotator

[backnotprop/plannotator](https://github.com/backnotprop/plannotator) · Apache-2.0+MIT · ★ 14k · 11 here

The workspace to stay in the loop and on top of agents - shape, decide, plan, annotate, review code, share with team, and send all feedback to agents with one click.

| Skill | What it does |
|---|---|
| [plannotator](../skills/dev-workflow/plannotator/plannotator/) | Reference for using Plannotator (its `plannotator` tool when you have one, otherwise the CLI): plan review, code review, annotating files, URLs, folders, and running… |
| [plannotator-annotate](../skills/dev-workflow/plannotator/plannotator-annotate/) | Open Plannotator's annotation UI for a file, folder, or URL, then address the returned annotations. |
| [plannotator-compound](../skills/dev-workflow/plannotator/plannotator-compound/) | Analyze a user's Plannotator plan archive to extract denial patterns, feedback taxonomy, evolution over time, and actionable prompt improvements — then produce a… |
| [plannotator-inbox](../skills/dev-workflow/plannotator/plannotator-inbox/) | Open the Plannotator Inbox in the browser (starting it if needed), say its address, and learn how to use the Inbox for the rest of the session. |
| [plannotator-last](../skills/dev-workflow/plannotator/plannotator-last/) | Open Plannotator on the latest rendered assistant message and use the returned annotations to revise that message or continue. |
| [plannotator-review](../skills/dev-workflow/plannotator/plannotator-review/) | Open Plannotator's browser-based code review UI and address the returned feedback. |
| [plannotator-setup-goal](../skills/dev-workflow/plannotator/plannotator-setup-goal/) | Turn an idea or objective into a goal package for /goal. Interviews the user, builds a reviewed fact sheet via Plannotator, then explores the codebase to produce an… |
| [plannotator-visual-explainer](../skills/dev-workflow/plannotator/plannotator-visual-explainer/) | Generate self-contained HTML visualizations with Plannotator theming. Use for implementation plans, PR explainers, architecture diagrams, data tables, slide decks, and… |
| [release-plannotator](../skills/dev-workflow/plannotator/release-plannotator/) | Prepare and execute a Plannotator release — draft release notes with full contributor credit, bump versions across all package files, build in dependency order, and kick… |
| [review-renovate](../skills/dev-workflow/plannotator/review-renovate/) | Review Renovate bot PRs that update GitHub Actions dependencies. Verifies supply chain integrity by checking pinned commit SHAs against upstream tagged releases, reviews… |
| [update-deps](../skills/dev-workflow/plannotator/update-deps/) | Audit and update npm/Bun dependencies with supply chain integrity checks — verifies maintainers, publish age, tarball diffs, and provenance before bumping. Defers risky… |

## bug-hunter

[codexstar69/bug-hunter](https://github.com/codexstar69/bug-hunter) · MIT · ★ 549 · 10 here, 1 linked

Adversarial AI bug hunter with auto-fix skill for Claude Code, Cursor, Codex CLI, GitHub Copilot CLI, Kiro CLI, Opencode, Pi Coding Agent, and more. Multi-agent pipeline finds security vulnerabilities, logic errors, and runtime bugs — then fixes them autonomously on a safe branch.

| Skill | What it does |
|---|---|
| [commit-security-scan](../skills/dev-workflow/bug-hunter/commit-security-scan/) | Scan code changes for security vulnerabilities using Bug Hunter-native artifacts and STRIDE context. Use whenever the user asks for PR security review, commit-diff… |
| [doc-lookup](../skills/dev-workflow/bug-hunter/doc-lookup/) | Unified documentation lookup for Bug Hunter agents. Uses Context Hub (chub) as primary source with Context7 API fallback. Provides verified library/framework… |
| [fixer](../skills/dev-workflow/bug-hunter/fixer/) | Surgical code fixer for Bug Hunter. Implements minimal, precise fixes for verified bugs. Uses doc-lookup (Context Hub + Context7) to verify correct API usage in patches… |
| [hunter](../skills/dev-workflow/bug-hunter/hunter/) | Behavioral code analysis for Bug Hunter. Finds logic, security, concurrency, and contract defects with traced runtime triggers and structured JSON evidence. |
| [recon](../skills/dev-workflow/bug-hunter/recon/) | Triage enrichment for Bug Hunter. Maps tech stack, trust, state, error, concurrency, and service boundaries without reclassifying triage's files or reporting bugs. |
| [referee](../skills/dev-workflow/bug-hunter/referee/) | Final arbiter for Bug Hunter. Independently verifies behavioral findings, resolves Skeptic challenges, and calibrates severity and confidence. |
| [security-review](../skills/dev-workflow/bug-hunter/security-review/) | Run a focused STRIDE-based security review using Bug Hunter-native artifacts. Use whenever the user asks for a full security audit, repository security review, weekly… |
| [skeptic](../skills/dev-workflow/bug-hunter/skeptic/) | Adversarial reviewer for Bug Hunter. Challenges each behavioral finding against actual code, checks defenses, and preserves unresolved cases for independent review. |
| [threat-model-generation](../skills/dev-workflow/bug-hunter/threat-model-generation/) | Generate or refresh a STRIDE-based threat model for the current repository using Bug Hunter-native artifacts. Use whenever the repository has no threat model yet, the… |
| [vulnerability-validation](../skills/dev-workflow/bug-hunter/vulnerability-validation/) | Validate security findings for exploitability, reachability, and real-world impact using Bug Hunter-native findings artifacts. Use after security scans, before patch… |
| [bug-hunter ↗](https://github.com/codexstar69/bug-hunter) | Precision-first adversarial bug hunting for runtime, logic, data, concurrency, and security defects. Uses deterministic risk triage, evidence-bounded retrieval… *(Too big to copy here (39 MB): install it from the source.)* |

## defending-code-reference-harness

[anthropics/defending-code-reference-harness](https://github.com/anthropics/defending-code-reference-harness) · Apache-2.0 · ★ 7.7k · 9 here

Skills for threat modeling, scanning, triage, patching, plus an autonomous scanning harness you can /customize

| Skill | What it does |
|---|---|
| [customize](../skills/dev-workflow/defending-code-reference-harness/customize/) | Adapt this C/C++ ASAN vulnerability pipeline to a different vulnerability class, target shape, language, or detection mechanism. Use when the user wants to port… |
| [dnr-hunt](../skills/dev-workflow/defending-code-reference-harness/dnr-hunt/) | Proactive threat hunt over web/application logs — no alert in hand. Profiles the corpus, runs a hypothesis-driven hunt loop with a mandatory written ledger, confirms… |
| [dnr-respond](../skills/dev-workflow/defending-code-reference-harness/dnr-respond/) | Incident response workup for a lead in hand — an alert, an IOC, or a /dnr-hunt finding. Scopes the lead across the logs, verdicts whether the attack succeeded… |
| [patch](../skills/dev-workflow/defending-code-reference-harness/patch/) | Generate candidate fixes for verified security findings. Consumes TRIAGE.json (preferred), VULN-FINDINGS.json, INCIDENTS.json, or a vuln-pipeline results directory… |
| [quickstart](../skills/dev-workflow/defending-code-reference-harness/quickstart/) | The front door for this repo. With no argument: a 30-second intro, then an offer to walk you through your first run on the canary target. With a question: answers it… |
| [threat-model](../skills/dev-workflow/defending-code-reference-harness/threat-model/) | Build a threat model for a target codebase. Three modes: "interview" walks an application owner through the four-question framework and produces a threat model from… |
| [triage](../skills/dev-workflow/defending-code-reference-harness/triage/) | Triage a batch of raw security findings. Verify each is real, collapse duplicates, re-rank by derived exploitability, and tag with an owner. Takes a directory or file of… |
| [verify](../skills/dev-workflow/defending-code-reference-harness/verify/) | Verify harness changes end-to-end without docker — drive the real pinned CLI against a header-capturing stub server with the exact env resolve_auth_env() produces. |
| [vuln-scan](../skills/dev-workflow/defending-code-reference-harness/vuln-scan/) | Static source-code vulnerability scan. Reads a target directory (and THREAT_MODEL.md if present), spawns parallel review subagents per focus area, and writes… |

## Understand-Anything

[Egonex-AI/Understand-Anything](https://github.com/Egonex-AI/Understand-Anything) · MIT · ★ 90.6k · 9 here

Graphs that teach > graphs that impress. Turn any code into an interactive knowledge graph you can explore, search, and ask questions about. Works with Claude Code, Codex, Cursor, Copilot, Gemini CLI, and more.

| Skill | What it does |
|---|---|
| [understand](../skills/dev-workflow/Understand-Anything/understand/) | Analyze a codebase to produce an interactive knowledge graph for understanding architecture, components, and relationships |
| [understand-chat](../skills/dev-workflow/Understand-Anything/understand-chat/) | Use when you need to ask questions about a codebase or understand code using a knowledge graph |
| [understand-dashboard](../skills/dev-workflow/Understand-Anything/understand-dashboard/) | Launch the interactive web dashboard to visualize a codebase's knowledge graph |
| [understand-diff](../skills/dev-workflow/Understand-Anything/understand-diff/) | Use when you need to analyze git diffs or pull requests to understand what changed, affected components, and risks |
| [understand-domain](../skills/dev-workflow/Understand-Anything/understand-domain/) | Extract business domain knowledge from a codebase and generate an interactive domain flow graph. Works standalone (lightweight scan) or derives from an existing… |
| [understand-explain](../skills/dev-workflow/Understand-Anything/understand-explain/) | Use when you need a deep-dive explanation of a specific file, function, or module in the codebase |
| [understand-figma](../skills/dev-workflow/Understand-Anything/understand-figma/) | Analyze a Figma file via the Figma REST API and generate an interactive design knowledge graph (pages, screens, components, component sets, instances, design tokens)… |
| [understand-knowledge](../skills/dev-workflow/Understand-Anything/understand-knowledge/) | Analyze a Karpathy-pattern LLM wiki knowledge base and generate an interactive knowledge graph with entity extraction, implicit relationships, and topic clustering. |
| [understand-onboard](../skills/dev-workflow/Understand-Anything/understand-onboard/) | Use when you need to generate an onboarding guide for new team members joining a project |

## ghostsecurity-skills

[ghostsecurity/skills](https://github.com/ghostsecurity/skills) · Apache-2.0 · ★ 437 · 8 here

Ghost Security's collection of AppSec skills for AI coding agents

| Skill | What it does |
|---|---|
| [ghost-exo](../skills/dev-workflow/ghostsecurity-skills/ghost-exo/) | The single interface for building, improving, and debugging exo workflows. Routes to one of three intents. BUILD takes a rough idea, or an agent template slug from the… |
| [ghost-proxy](../skills/dev-workflow/ghostsecurity-skills/ghost-proxy/) | Starts and controls the reaper MITM proxy to capture, inspect, search, and replay HTTP/HTTPS traffic between clients and servers. Capabilities include starting/stopping… |
| [ghost-repo-context](../skills/dev-workflow/ghostsecurity-skills/ghost-repo-context/) | Scans directory structure, detects projects, maps dependencies, and documents code organization into a repo.md file. Use when the user needs a codebase overview, project… |
| [ghost-report](../skills/dev-workflow/ghostsecurity-skills/ghost-report/) | Ghost Security — combined security report. Aggregates findings from all scan skills (scan-deps, scan-secrets, scan-code) into a single prioritized report focused on the… |
| [ghost-scan-code](../skills/dev-workflow/ghostsecurity-skills/ghost-scan-code/) | Ghost Security - SAST code scanner. Finds security vulnerabilities in source code by planning and executing targeted scans for issues like SQL injection, XSS, BOLA… |
| [ghost-scan-deps](../skills/dev-workflow/ghostsecurity-skills/ghost-scan-deps/) | Ghost Security - Software Composition Analysis (SCA) scanner. Scans dependency lockfiles for known vulnerabilities, identifies CVEs, and generates findings with severity… |
| [ghost-scan-secrets](../skills/dev-workflow/ghostsecurity-skills/ghost-scan-secrets/) | Ghost Security - Secrets and credentials scanner. Scans codebase for leaked API keys, tokens, passwords, and sensitive data. Detects hardcoded secrets and generates… |
| [ghost-validate](../skills/dev-workflow/ghostsecurity-skills/ghost-validate/) | This skill should be used when the user asks to "validate a finding", "check if a vulnerability is real", "triage a security finding", "confirm a vulnerability"… |

## obsidian-skills

[obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) · MIT · ★ 58.3k · 7 here

Teach your agent to use Obsidian and open formats including Markdown, Bases, JSON Canvas.

| Skill | What it does |
|---|---|
| [defuddle](../skills/dev-workflow/obsidian-skills/defuddle/) | Extract clean Markdown from HTML pages with Defuddle CLI. |
| [json-canvas](../skills/dev-workflow/obsidian-skills/json-canvas/) | Create and edit JSON Canvas files (.canvas) with nodes, edges, groups, and connections. Use when working with .canvas files, creating visual canvases, mind maps… |
| [knap](../skills/dev-workflow/obsidian-skills/knap/) | Render Markdown from templates and structured data using Knap CLI. Use when the user asks to apply a Knap template, turn JSON or CSV data into notes, batch-generate… |
| [obsidian-bases](../skills/dev-workflow/obsidian-skills/obsidian-bases/) | Create and edit Obsidian Bases (.base files) with views, filters, formulas, and summaries. Use when working with .base files, creating database-like views of notes, or… |
| [obsidian-cli](../skills/dev-workflow/obsidian-skills/obsidian-cli/) | Interact with Obsidian vaults using the Obsidian CLI to read, create, search, and manage notes, tasks, properties, and more. Also supports plugin and theme development… |
| [obsidian-headless](../skills/dev-workflow/obsidian-skills/obsidian-headless/) | Sync and publish Obsidian vaults from the command line with Obsidian Headless (`ob`), without the desktop app. Use when the user wants to set up or run Obsidian Sync or… |
| [obsidian-markdown](../skills/dev-workflow/obsidian-skills/obsidian-markdown/) | Create and edit Obsidian Flavored Markdown with wikilinks, embeds, callouts, properties, and other Obsidian-specific syntax. Use when working with .md files in Obsidian… |

## planning-with-files

[OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) · MIT · ★ 28.5k · 7 here

Planning with Files (PWF) is a Markdown planning skill for AI coding agents. Resume work after a context reset, keep parallel tasks separate and record what was tested. Works with Claude Code, Codex, Cursor, OpenCode, GitHub Copilot, Hermes Agent and Pi.

| Skill | What it does |
|---|---|
| [planning-with-files](../skills/dev-workflow/planning-with-files/planning-with-files/) | Persistent file-based planning for multi-step AI-agent work. Keeps task_plan.md, findings.md, and progress.md on disk; lifecycle hooks inject selected project planning… |
| [planning-with-files-ar](../skills/dev-workflow/planning-with-files/planning-with-files-ar/) | تخطيط مستمر قائم على الملفات لعمل وكلاء الذكاء الاصطناعي متعدد الخطوات. يحتفظ بملفات task_plan.md و findings.md و progress.md على القرص، وتحقن خطافات دورة الحياة سياق… |
| [planning-with-files-de](../skills/dev-workflow/planning-with-files/planning-with-files-de/) | Persistente dateibasierte Planung für mehrstufige Arbeit mit KI-Agenten. Hält task_plan.md, findings.md und progress.md auf dem Datenträger; Lebenszyklus-Hooks speisen… |
| [planning-with-files-es](../skills/dev-workflow/planning-with-files/planning-with-files-es/) | Planificación persistente basada en archivos para tareas multipaso de agentes de IA. Mantiene task_plan.md, findings.md y progress.md en disco; los hooks del ciclo de… |
| [planning-with-files-zh](../skills/dev-workflow/planning-with-files/planning-with-files-zh/) | 用于多步骤 AI 代理工作的持久化文件规划系统。将 task_plan.md、findings.md 和 progress.md 保存在磁盘上，生命周期钩子会注入选定的项目规划上下文。自动恢复只读取项目规划文件。只有显式运行 session-catchup.py --metadata 才会检查本机同项目的会话元数据；--replay… |
| [planning-with-files-zht](../skills/dev-workflow/planning-with-files/planning-with-files-zht/) | 用於多步驟 AI 代理工作的持久化檔案規劃。將 task_plan.md、findings.md 與 progress.md 保存在磁碟上，生命週期鉤子會注入選定的專案規劃內容。自動恢復只讀取專案規劃檔案；只有明確執行 session-catchup.py --metadata… |
| [secure-planning-with-files](../skills/dev-workflow/planning-with-files/secure-planning-with-files/) | Explicit Linux file-based planning for multi-step tasks. Maintains bounded untrusted Markdown notes under a selected plan ID without hooks, session-history replay, or… |

## cc-safety-net

[kenryu42/cc-safety-net](https://github.com/kenryu42/cc-safety-net) · MIT · ★ 1.9k · 6 here

A pre-execution guard for AI coding agents. It blocks destructive Git and file system commands, plus common attempts to access sensitive files, before a tool call runs. Supports Amp Code, Antigravity CLI, Claude Code, Codex, Cursor, DeepSeek Harness, Devin CLI, GitHub Copilot CLI, Grok Build…

| Skill | What it does |
|---|---|
| [cc-safety-net](../skills/dev-workflow/cc-safety-net/cc-safety-net/) | Operate CC Safety Net: explain why a command was blocked, triage false positives, configure custom rulebooks, manage agent CLI integrations, and diagnose protection. |
| [ccsn-find-simplifications](../skills/dev-workflow/cc-safety-net/ccsn-find-simplifications/) | Use when working in the cc-safety-net repo to find non-obvious simplification candidates: dead, duplicated, speculative, over-built, or contract-exceeding surfaces in… |
| [ccsn-no-comments](../skills/dev-workflow/cc-safety-net/ccsn-no-comments/) | Use in the cc-safety-net repo when `bun run lint:comments` or `bun run check` reports a comment, a stale comment-allowlist entry, or a file it cannot parse, and before… |
| [release-notes](../skills/dev-workflow/cc-safety-net/release-notes/) | Generate and publish concise, evidence-based notes in the body of the latest existing GitHub Release. Use only when the user explicitly invokes `$release-notes` or… |
| [verify-ccsn](../skills/dev-workflow/cc-safety-net/verify-ccsn/) | Launch and drive the real cc-safety-net CLI — the hook decision path, explain, status/doctor/statusline, logs, rule and policy config, and the local policy GUI — against… |
| [verify-project-tighten-only](../skills/dev-workflow/cc-safety-net/verify-project-tighten-only/) | Use in the cc-safety-net repo before finishing any change to how a project policy merges with the user policy or how a merged policy turns into protections… |

## ponytail

[DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) · MIT · ★ 180k · 6 here

Makes your AI agent think like the laziest senior dev in the room. The best code is the code you never wrote.

| Skill | What it does |
|---|---|
| [ponytail](../skills/dev-workflow/ponytail/ponytail/) | Lazy senior dev mode: the smallest change that fully solves the task, and a reply a busy human understands in one read. Use on any coding task (writing, fixing… |
| [ponytail-audit](../skills/dev-workflow/ponytail/ponytail-audit/) | Quality audit of a whole repo: bugs, security holes, what breaks under real load, risky code without tests, slow paths, and what to delete, merge or split. Ranked, each… |
| [ponytail-debt](../skills/dev-workflow/ponytail/ponytail-debt/) | List every `shortcut:` comment (and older `ponytail:` ones) as a debt ledger. One-shot report, changes nothing. Use for "ponytail debt", "what did ponytail defer", "list… |
| [ponytail-gain](../skills/dev-workflow/ponytail/ponytail-gain/) | Show ponytail's measured savings (code, cost, speed) from the benchmark. One-shot display. Use for /ponytail-gain, "what does ponytail save", "ponytail impact". |
| [ponytail-help](../skills/dev-workflow/ponytail/ponytail-help/) | Quick reference for ponytail levels, skills and commands. One-shot display. Use for /ponytail-help, "ponytail help", "how do I use ponytail". |
| [ponytail-review](../skills/dev-workflow/ponytail/ponytail-review/) | Quality review of a change: is the logic right, is it safe, does it hold under real load, is risky code tested, is it fast enough, and is every line needed. Reads the… |

## repomix

[yamadashy/repomix](https://github.com/yamadashy/repomix) · MIT · ★ 29.1k · 6 here

📦 Repomix is a powerful tool that packs your entire repository into a single, AI-friendly file. Perfect for when you need to feed your codebase to Large Language Models (LLMs) or other AI tools like Claude, ChatGPT, DeepSeek, Perplexity, Gemini, Gemma, Llama, Grok, and more.

| Skill | What it does |
|---|---|
| [agent-carnet](../skills/dev-workflow/repomix/agent-carnet/) | Use this skill when the user asks to save, recall, find, or organize notes. Triggers on: 'remember this', 'save this', 'note this', 'what did we discuss about...'… |
| [browser-extension-developer](../skills/dev-workflow/repomix/browser-extension-developer/) | Use this skill when developing or maintaining browser extension code in the `browser/` directory, including Chrome/Firefox/Edge compatibility, content scripts… |
| [contextual-commit](../skills/dev-workflow/repomix/contextual-commit/) | Write contextual commits that capture intent, decisions, and constraints alongside code changes. Use when committing code, finishing a task, or when the user asks to… |
| [repomix](../skills/dev-workflow/repomix/repomix/) | Pack and analyze codebases into AI-friendly single files using Repomix. Use when the user wants to explore repositories, analyze code structure, find patterns, check… |
| [repomix-explorer](../skills/dev-workflow/repomix/repomix-explorer/) | Analyze or explore a codebase (remote or local repository) by packing it with the Repomix CLI, then reading and searching the generated output. Use when the user wants a… |
| [website-maintainer](../skills/dev-workflow/repomix/website-maintainer/) | Use this skill when working on the Repomix documentation website in `website/` directory, including VitePress configuration, multi-language content, or translation… |

## SkillEvaluator

[NVIDIA/SkillEvaluator](https://github.com/NVIDIA/SkillEvaluator) · Apache-2.0 · ★ 4.7k · 6 here

Multi-tier framework for evaluating AI agent skills and plugins with quality gates, security scanning, harness compatibility checks, semantic overlap detection, synthetic evaluation dataset generation, and live agent evaluation that measures how skills affect agent behavior. Ships reusable CI…

| Skill | What it does |
|---|---|
| [api-caller](../skills/dev-workflow/SkillEvaluator/api-caller/) | Call any REST API dynamically. Make GET, POST, PUT, DELETE requests to any endpoint with custom headers and JSON body. |
| [calculator](../skills/dev-workflow/SkillEvaluator/calculator/) | Evaluate mathematical expressions and unit conversions. Handles arithmetic, percentages, exponents, and common unit conversions (temperature, distance, weight). No… |
| [create-custom-grader](../skills/dev-workflow/SkillEvaluator/create-custom-grader/) | Use when converting an existing benchmark, rubric, verifier, task YAML/JSON, or domain check into SkillEvaluator BYOG/BYOT custom evaluation. |
| [skillevaluator](../skills/dev-workflow/SkillEvaluator/skillevaluator/) | Run and interpret SkillEvaluator for agent skills. Use for any skill benchmark or eval - validating or scoring a SKILL.md, writing evals.json test cases or evals config… |
| [task-list](../skills/dev-workflow/SkillEvaluator/task-list/) | Required for 4+ step requests; add tasks at start and update status after each step. |
| [text-analyzer](../skills/dev-workflow/SkillEvaluator/text-analyzer/) | Analyze text content and produce statistics including word count, line count, character count, sentence count, average word length, and most frequent words. Use when… |

## mise

[jdx/mise](https://github.com/jdx/mise) · MIT · ★ 35.8k · 5 here

dev tools, env vars, task runner

| Skill | What it does |
|---|---|
| [entire-search](../skills/dev-workflow/mise/entire-search/) | Search Entire checkpoint history and transcripts with `entire search --json`. Use proactively when the user asks about previous work, commits, sessions, prompts, or… |
| [jouet-init](../skills/dev-workflow/mise/jouet-init/) | Configure jouet for a project's actual build, test and agent workflows when setting it up or investigating why it is not helping. Inspect the project and timing history… |
| [pr-description](../skills/dev-workflow/mise/pr-description/) | How to write or revise a mise pull request title and description. PR titles and bodies feed the release notes, so use this whenever opening a PR, editing a PR body, or… |
| [registry-submission](../skills/dev-workflow/mise/registry-submission/) | Rules for adding a new tool or shorthand to mise's `registry/` — the popularity bar, the required user warning and popularity check, the PR's Popularity section, and… |
| [update-aube](../skills/dev-workflow/mise/update-aube/) | Procedure for bumping the aube package manager that mise embeds for its npm backend (the `aube` and `aube-registry` crates). Use when updating aube, reviewing an aube… |

## rea

[morluto/rea](https://github.com/morluto/rea) · MIT · ★ 407.2k · 5 here

Reverse engineer anything with agents, from app behavior down to native binaries.

| Skill | What it does |
|---|---|
| [rea-analysis-optimization](../skills/dev-workflow/rea/rea-analysis-optimization/) | Optimize REA providers and shared analysis workflows for agent context, latency, CPU, and memory while preserving correctness and Evidence. Use for analysis bottlenecks… |
| [rea-changelog-update](../skills/dev-workflow/rea/rea-changelog-update/) | Prepare or rewrite REA release changelogs and GitHub release notes from pinned Git history, with verified contributor thanks and Release Please synchronization. |
| [rea-ci-tests-audit](../skills/dev-workflow/rea/rea-ci-tests-audit/) | Audit REA CI and test suites for correctness, fixture drift, false passes, and measured performance; use for suite or workflow investigations and efficiency changes… |
| [rea-tool-design](../skills/dev-workflow/rea/rea-tool-design/) | Design or change REA investigation tools, CLI/MCP contracts, provider capabilities, and Evidence semantics. |
| [reverse-engineer-anything](../skills/dev-workflow/rea/reverse-engineer-anything/) | Reverse engineer native, managed, Electron/JavaScript, packaged, firmware, and browser targets with REA, and build agent environments (AgentEnv bundles) of web… |

## codex-plugin-cc

[openai/codex-plugin-cc](https://github.com/openai/codex-plugin-cc) · Apache-2.0 · ★ 34.7k · 3 here

Use Codex from Claude Code to review code or delegate tasks.

| Skill | What it does |
|---|---|
| [codex-cli-runtime](../skills/dev-workflow/codex-plugin-cc/codex-cli-runtime/) | Internal helper contract for calling the codex-companion runtime from Claude Code |
| [codex-result-handling](../skills/dev-workflow/codex-plugin-cc/codex-result-handling/) | Internal guidance for presenting Codex helper output back to the user |
| [gpt-5-4-prompting](../skills/dev-workflow/codex-plugin-cc/gpt-5-4-prompting/) | Internal guidance for composing Codex and GPT-5.4 prompts for coding, review, diagnosis, and research tasks inside the Codex Claude Code plugin |

## open-saas

[wasp-lang/open-saas](https://github.com/wasp-lang/open-saas) · MIT · ★ 16.2k · 3 here

A 100% free modern JS SaaS boilerplate (React, NodeJS, Prisma). Full-featured: Auth (email, google, github, slack, MS), Email sending, Background jobs, Landing page, Payments (Stripe, Polar.sh), Shadcn UI, S3 file upload. AI-ready with tailored AGENTS.md, skills, and Claude Code plugin. One cmd…

| Skill | What it does |
|---|---|
| [add-wasp-skills](../skills/dev-workflow/open-saas/add-wasp-skills/) | Install Wasp agent skills (plugins) that add Wasp knowledge and best practices to your AI coding tools. |
| [getting-started](../skills/dev-workflow/open-saas/getting-started/) | Get started with your Open SaaS project — fetches docs, checks Wasp installation, and helps you start your database and app. |
| [guided-tour](../skills/dev-workflow/open-saas/guided-tour/) | Take a guided tour of Open SaaS — walks you through step-by-step through the project structure, features, and customization checklist. |

## openwiki

[langchain-ai/openwiki](https://github.com/langchain-ai/openwiki) · MIT · ★ 17.6k · 3 here

OpenWiki is a CLI that writes and maintains agent documentation for your codebase.

| Skill | What it does |
|---|---|
| [mermaid-diagrams](../skills/dev-workflow/openwiki/mermaid-diagrams/) | Embed Mermaid diagrams in generated wiki pages. Use whenever documenting a runtime or request flow, a call sequence, a state machine or lifecycle, a data model or entity… |
| [openwiki](../skills/dev-workflow/openwiki/openwiki/) | Search and read an existing repository OpenWiki when requested or needed to resolve a concrete architecture or dependency uncertainty, or initialize and update one… |
| [write-connector](../skills/dev-workflow/openwiki/write-connector/) | Add a new built-in OpenWiki source connector. Use when a user asks to create or implement an OpenWiki connector. |

## vercel-skills-cli

[vercel-labs/skills](https://github.com/vercel-labs/skills) · MIT · ★ 37.1k · 3 here

The open agent skills tool - npx skills

| Skill | What it does |
|---|---|
| [find-skills](../skills/dev-workflow/vercel-skills-cli/find-skills/) | Helps users discover and install agent skills when they ask questions like "how do I do X", "find a skill for X", "is there a skill that can...", or express interest in… |
| [pr-labeling](../skills/dev-workflow/vercel-skills-cli/pr-labeling/) | Classify a skills CLI pull request from its description and patch, while respecting existing labels. |
| [triage](../skills/dev-workflow/vercel-skills-cli/triage/) | Identify focused, evidence-backed skills CLI bug fixes worth quuu's attention. |

## agent-recall

[JCodesMore/agent-recall](https://github.com/JCodesMore/agent-recall) · Apache-2.0 · ★ 17 · 1 here

Let your AI agents find and read any past conversation from Claude Code, Codex, OpenCode and Cursor.

| Skill | What it does |
|---|---|
| [agent-recall](../skills/dev-workflow/agent-recall/agent-recall/) | Search and read the user's past conversations with Claude Code, Codex, OpenCode and Cursor. Use when the user mentions earlier work or another chat ("we discussed"… |

## agentguard

[GoPlusSecurity/agentguard](https://github.com/GoPlusSecurity/agentguard) · MIT · ★ 489 · 1 here

Security guard for AI agents — blocks malicious skills, prevents data leaks, protects secrets. 24 detection rules, runtime action evaluation, trust registry.

| Skill | What it does |
|---|---|
| [agentguard](../skills/dev-workflow/agentguard/agentguard/) | GoPlus AgentGuard — AI agent security guard. Run /agentguard checkup for a full security health check, scans all installed skills, checks credentials, permissions, and… |

## andrej-karpathy-skills

[multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) · ★ 226.4k · 1 here

A single CLAUDE.md file to improve Claude Code behavior, derived from Andrej Karpathy's observations on LLM coding pitfalls.

| Skill | What it does |
|---|---|
| [karpathy-guidelines](../skills/dev-workflow/andrej-karpathy-skills/karpathy-guidelines/) | Behavioral guidelines to reduce common LLM coding mistakes. Use when writing, reviewing, or refactoring code to avoid overcomplication, make surgical changes, surface… |

## ax

[google/ax](https://github.com/google/ax) · Apache-2.0 · ★ 15.3k · 1 here

Agent Executor (AX) is Google's open agentic orchestration runtime

| Skill | What it does |
|---|---|
| [substrate](../skills/dev-workflow/ax/substrate/) | How AX depends on Agent Substrate (modules, address contract, mocks, version bumps, E2E pin). Load when touching internal/substrate, bumping Substrate, or triaging make… |

## claude-code-owasp

[agamm/claude-code-owasp](https://github.com/agamm/claude-code-owasp) · MIT · ★ 427 · 1 here

Claude Code skill for OWASP security best practices (2025-2026). Includes Top 10:2025, ASVS 5.0, Agentic AI security, and 20+ language-specific security quirks.

| Skill | What it does |
|---|---|
| [owasp-security](../skills/dev-workflow/claude-code-owasp/owasp-security/) | Reviews code for security vulnerabilities and guides secure implementation using OWASP Top 10:2025, ASVS 5.0, the OWASP Top 10 for LLM Applications (2026), and the OWASP… |

## floorplan

[haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan) · MIT · ★ 1.2k · 1 here

See how your app actually fits together. An interactive, plain-English map of your codebase, drawn by Claude or Codex.

| Skill | What it does |
|---|---|
| [floorplan](../skills/dev-workflow/floorplan/floorplan/) | Draw a floorplan of an app's codebase (one repo or several side by side), an interactive node-graph map where every subsystem, module, file and HTTP route has a… |

## i-have-adhd

[ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd) · MIT · ★ 63k · 1 here

A skill to stop your coding agent from burying the answer. ADHD-friendly output.

| Skill | What it does |
|---|---|
| [i-have-adhd](../skills/dev-workflow/i-have-adhd/i-have-adhd/) | Shape output for a reader with ADHD: lead with the next action, number multi-step work, restate state across turns, suppress tangents, give specific time estimates, make… |

## launch-ready

[Ansh-Vortex/launch-ready](https://github.com/Ansh-Vortex/launch-ready) · MIT · ★ 1 · 1 here

Pre-launch audit skill for Claude Code, Codex and Antigravity. Checks your website against 776 production-readiness checks, fixes what you approve, and gives a GO / NO-GO verdict with a launch plan.

| Skill | What it does |
|---|---|
| [launch-ready](../skills/dev-workflow/launch-ready/launch-ready/) | Audits a website or web app before it goes live, then fixes the problems the user approves. It first works out what the project is, then checks everything that should be… |

## phone-harness

[phone-harness/phone-harness](https://github.com/phone-harness/phone-harness) · MIT · ★ 6.4k · 1 here

let your agent control your phone

| Skill | What it does |
|---|---|
| [phone-harness](../skills/dev-workflow/phone-harness/phone-harness/) | Control the user's phone - an iPhone through the Mac's iPhone Mirroring window, an Android over adb, a rented cloud Android, or a cloud iPhone over HTTPS: open apps… |

## prompt-master

[nidhinjs/prompt-master](https://github.com/nidhinjs/prompt-master) · MIT · ★ 16.2k · 1 here

A Claude skill that writes the accurate prompts for any AI tool. Zero tokens or credits wasted. Full context and memory retention

| Skill | What it does |
|---|---|
| [prompt-master](../skills/dev-workflow/prompt-master/prompt-master/) | Generates optimized prompts for AI tools. Activates only when the user explicitly asks to write, fix, improve, or adapt a prompt for a specific AI tool (LLM, Cursor… |

## pya

[AgriciDaniel/pya](https://github.com/AgriciDaniel/pya) · MIT · ★ 271 · 1 here

PYA (Protect Your Ass): security audit plugin for Claude Code. 9 specialist agents, a dated threat feed, verified findings, offline by default.

| Skill | What it does |
|---|---|
| [pya](../skills/dev-workflow/pya/pya/) | Audits a codebase for security problems with parallel read-only specialist agents and a verifier pass. Covers code vulnerabilities, authorization, secrets, dependencies… |

## security-audit-skill

[cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) · MIT · ★ 59.4k · 1 here

A coding-agent skill for multi-phase security audits with independently verified, machine-readable findings

| Skill | What it does |
|---|---|
| [security-audit](../skills/dev-workflow/security-audit-skill/security-audit/) | Security guidance and vulnerability review for codebases, APIs, services, CLI tools, libraries, and daemons. Use for security questions, focused reviews, vulnerability… |

## skillspector

[NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) · Apache-2.0 · ★ 23.3k · 1 here

Security scanner for AI agent skills. Detect vulnerabilities, malicious patterns, security risks, prompt injection, data exfiltration, and supply-chain risks in Claude Code, Codex, and MCP skills before you install them.

| Skill | What it does |
|---|---|
| [skill-inspector](../skills/dev-workflow/skillspector/skill-inspector/) | Review AI agent skills before installation using NVIDIA SkillSpector and source-aware semantic review. Use when asked whether a skill or downloaded skill folder is safe… |

## vbsec

[tanviet12/vbsec](https://github.com/tanviet12/vbsec) · MIT · ★ 323 · 1 here

Security scanning skill for Claude Code, Codex and Antigravity. Finds the 21 most common vulnerabilities in AI-written code and shows how to fix each one.

| Skill | What it does |
|---|---|
| [vbs-scan-security](../skills/dev-workflow/vbsec/vbs-scan-security/) | Use when scanning code for security vulnerabilities. Use when user says "scan security", "kiểm tra bảo mật", "security audit", "review security", or invokes… |

## visual-explainer

[nicobailon/visual-explainer](https://github.com/nicobailon/visual-explainer) · MIT · ★ 10.9k · 1 here

Agent skill that generates rich HTML pages or slide decks for diagrams, diff reviews, plan audits, data tables, and project recaps

| Skill | What it does |
|---|---|
| [visual-explainer](../skills/dev-workflow/visual-explainer/visual-explainer/) | Generate self-contained HTML visual explanations for systems, code changes, plans, data, and technical concepts. Use for diagrams, architecture overviews, diff or plan… |

## GitNexus

[abhigyanpatwari/GitNexus](https://github.com/abhigyanpatwari/GitNexus) · PolyForm-Noncommercial · ★ 48.3k · 13 linked

GitNexus: The Zero-Server Code Intelligence Engine

| Skill | What it does |
|---|---|
| [gitnexus-cli ↗](https://github.com/abhigyanpatwari/GitNexus/tree/main/gitnexus-claude-plugin/skills/gitnexus-cli) | Use when the user needs to run GitNexus CLI commands like analyze/index a repo, check status, clean the index, generate a wiki, or list indexed repos. Examples: \"Index… *(Non-commercial licence: install it from the source.)* |
| [gitnexus-debugging ↗](https://github.com/abhigyanpatwari/GitNexus/tree/main/gitnexus-claude-plugin/skills/gitnexus-debugging) | Use when the user is debugging a bug, tracing an error, or asking why something fails. Examples: \"Why is X failing?\", \"Where does this error come from?\", \"Trace… *(Non-commercial licence: install it from the source.)* |
| [gitnexus-exploring ↗](https://github.com/abhigyanpatwari/GitNexus/tree/main/gitnexus-claude-plugin/skills/gitnexus-exploring) | Use when the user asks how code works, wants to understand architecture, trace execution flows, or explore unfamiliar parts of the codebase. Examples: \"How does X… *(Non-commercial licence: install it from the source.)* |
| [gitnexus-guide ↗](https://github.com/abhigyanpatwari/GitNexus/tree/main/gitnexus-claude-plugin/skills/gitnexus-guide) | Use when the user asks about GitNexus itself — available tools, how to query the knowledge graph, MCP resources, graph schema, or workflow reference. Examples: \"What… *(Non-commercial licence: install it from the source.)* |
| [gitnexus-impact-analysis ↗](https://github.com/abhigyanpatwari/GitNexus/tree/main/gitnexus-claude-plugin/skills/gitnexus-impact-analysis) | Use when the user wants to know what will break if they change something, or needs safety analysis before editing code. Examples: \"Is it safe to change X?\", \"What… *(Non-commercial licence: install it from the source.)* |
| [gitnexus-lfg ↗](https://github.com/abhigyanpatwari/GitNexus/tree/main/gitnexus-claude-plugin/skills/gitnexus-lfg) | Use when the user wants the GitNexus engineering pipeline run end-to-end on a task: gitnexus-plan (plan depth chosen up front), a blocking gate to execute with… *(Non-commercial licence: install it from the source.)* |
| [gitnexus-pdg-query ↗](https://github.com/abhigyanpatwari/GitNexus/tree/main/gitnexus-claude-plugin/skills/gitnexus-pdg-query) | Use when querying or extending GitNexus's PDG control/data-dependence surface (the `pdg_query` MCP tool, CDG/REACHING_DEF edges), or reasoning about \"what controls X\"… *(Non-commercial licence: install it from the source.)* |
| [gitnexus-plan ↗](https://github.com/abhigyanpatwari/GitNexus/tree/main/gitnexus-claude-plugin/skills/gitnexus-plan) | Use when you need a deep, implementation-ready engineering plan for a code change — built from GitNexus graph intelligence, statement-level PDG analysis, and targeted… *(Non-commercial licence: install it from the source.)* |
| [gitnexus-pr-swarm-review ↗](https://github.com/abhigyanpatwari/GitNexus/tree/main/.claude/skills/gitnexus-pr-swarm-review) | Run a GitNexus production-readiness pull request review using a coordinated reviewer swarm. *(Non-commercial licence: install it from the source.)* |
| [gitnexus-refactoring ↗](https://github.com/abhigyanpatwari/GitNexus/tree/main/gitnexus-claude-plugin/skills/gitnexus-refactoring) | Use when the user wants to rename, extract, split, move, or restructure code safely. Examples: \"Rename this function\", \"Extract this into a module\", \"Refactor this… *(Non-commercial licence: install it from the source.)* |
| [gitnexus-review ↗](https://github.com/abhigyanpatwari/GitNexus/tree/main/gitnexus-claude-plugin/skills/gitnexus-review) | Review code changes with GitNexus from a GitHub PR URL or number, a branch/ref or commit range, or local staged, unstaged, and untracked changes. Use when the user asks… *(Non-commercial licence: install it from the source.)* |
| [gitnexus-taint-analysis ↗](https://github.com/abhigyanpatwari/GitNexus/tree/main/gitnexus-claude-plugin/skills/gitnexus-taint-analysis) | Use when working on, reviewing, or extending GitNexus's CFG/taint/PDG subsystem (the `--pdg` layers), or when reasoning about source→sink data-flow findings. Examples… *(Non-commercial licence: install it from the source.)* |
| [gitnexus-work ↗](https://github.com/abhigyanpatwari/GitNexus/tree/main/gitnexus-claude-plugin/skills/gitnexus-work) | Use when executing an engineering plan produced by gitnexus-plan (or a small bounded task directly) — implements step by step with GitNexus impact checks before every… *(Non-commercial licence: install it from the source.)* |
