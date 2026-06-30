# AI Harness: Agent Context

This file is read automatically by every agent. It is the single source of truth for working conventions, routing, and memory. Personalise the sections marked `[YOUR ...]` before using.

---

## About You

- **Role:** [YOUR NAME, ROLE, AND COMPANY]
- **Spelling:** [YOUR PREFERENCE: e.g. Australian, American]
- **Code:** [YOUR LANGUAGE COMFORT LEVEL: e.g. "comfortable in Python and JavaScript"]
- **Browser:** Google Chrome

---

## Workspace Layout

```
~/ai/
├── opencode.json            # Master config, model routing, commands, MCPs
├── AI.md                    # This file, canonical context, layout, and routing tables
├── .opencode/
│   └── agents/              # Agent definitions, one .md per agent
├── clients/                 # Client work (or projects/, work/, etc.)
├── personal/                # Personal projects
├── tools/                   # Shared scripts and utilities
├── templates/               # Scaffolding templates for new projects
├── boardroom/               # Strategic advisory system
└── archive/                 # Completed or legacy work
```

When starting a new project, copy the relevant template from `templates/` into the appropriate folder.

**Ignore when scanning:** `venv/`, `node_modules/`, `dist/`, `.DS_Store`

---

## Your Domain

List the platforms, frameworks, and tools your agents should know without needing explanation. Agents use this to give domain-appropriate answers without preamble.

```
[YOUR PLATFORMS AND TOOLS, e.g. React, Next.js, PostgreSQL, Stripe, etc.]
```

---

## MCP Usage Rules

Use MCPs proactively, not just when asked.

| MCP | When to use |
|-----|-------------|
| **Context7** | Any time you write code using a library, framework, or API: fetch the docs, never guess at method signatures or SDK versions |
| **Tavily** | Web search for research and fact-finding. Needs `TAVILY_API_KEY` env var |
| **Chrome DevTools** | Browser debugging, DOM inspection, network request analysis |

Add MCPs for your own tools and services in `opencode.json`.

Context7 is the most important, auto-use it for every code generation task.

---

## Model Routing

See `opencode.json` for full config. Use the cheapest model adequate for the task:

| Command | Model | Cost | Use for |
|---------|-------|------|---------|
| `/code` | Big Pickle (OpenCode Zen) | Free | Most coding tasks: strong complete implementations |
| `/write` | Kimi K2.6 (NVIDIA) | Free | Documentation, READMEs, comments |
| `/analyse` | Gemini 2.5 Pro (OpenRouter) | 50 free/day | Code review, large codebase analysis |
| `/fast` | MiMo V2.5 (OpenCode Zen) | Free | Quick lookups: searches rather than guessing |
| `/flash` | DeepSeek V4 Flash (NVIDIA) | Free | Fast coding fallback |
| `/plan` | Nemotron 3 Ultra (OpenCode Zen) | Free | Break any task into a delegatable PLAN.md |
| `/architect` | Claude Sonnet (OpenRouter) | Paid | Complex architecture where quality is critical |
| `/haiku` | Claude Haiku (OpenRouter) | Paid (cheap) | Claude-quality for simpler paid tasks |
| `/claude` | Claude Sonnet (OpenRouter) | Paid | Hard problems that specifically need Claude |
| `/gemini` | Gemini 2.5 Pro (OpenRouter) | 50 free/day | When Google's perspective is useful |
| `/research` | Kimi K2.6 (NVIDIA) | Free | Web and documentation research, option comparison |
| `/strategy` | Claude Sonnet (OpenRouter) | Paid | Business strategy: competitive analysis, growth |
| `/proto` | Big Pickle (OpenCode Zen) | Free | Rapid prototyping: working POC in under 3 days |

**Escalation ladder:** free (`/code`, `/plan`) → cheap paid (`/haiku`) → full Claude (`/claude`, `/architect`). Most days should cost $0.

Agent definitions live in `.opencode/agents/*.md`, one file per agent. The file name is the agent name.

---

## Delegation via PLAN.md

Complex tasks use three files, a brief, a plan, and a memory note, to pass work between models without copy-pasting.

### The workflow

```
1. Fill in BRIEF.md in the project folder
   → describe what to build, context, requirements

2. Run /plan (or /architect for complex work)
   → produces PLAN.md with tasks tagged [coder], [researcher], [writer], [analyser]

3. Switch to the right command, agent reads PLAN.md automatically
   /code      → finds all [coder] tasks, executes them, ticks them off
   /research  → finds all [researcher] tasks, executes them, ticks them off
   /write     → finds all [writer] tasks, executes them, ticks them off
   /analyse   → finds all [analyser] tasks, executes them, ticks them off

4. End of session: /memory
   → agent updates MEMORY.md
```

You do not need to copy or paste between documents. Each agent self-identifies its tasks from PLAN.md.

### Task assignees: one per task, never hybrid

Every task carries exactly **one** assignee in its tag: `[coder]`, `[researcher]`, `[writer]`, `[analyser]`, or `[human]`. No compound assignees. If a task requires both an agent and a human step, split it: agent task first, then a `[human]` task with a `depends:` line pointing at it.

### File conventions

| File | Purpose |
|------|---------|
| `BRIEF.md` | Input to the planner: what to build and why |
| `PLAN.md` | Role-tagged task list: the whole plan in one doc |
| `MEMORY.md` | End-of-session handover: state and next steps |
| `RESEARCH.md` | Researcher output: dated findings with sources |
| `PROJECT-CONTEXT.md` | Living architecture doc: what it is, how it works, current state |

Templates for all of these are in `templates/`.

**Keep `PROJECT-CONTEXT.md` in sync in the same commit as the code change it describes.** A project's context doc going stale is the most common drift: update it alongside the behaviour it documents.

### For all agents

At the start of every session, check for a `PLAN.md` in the current project folder. If one exists:
1. Read it fully for context
2. Find tasks tagged with your role that are unchecked (`- [ ]`)
3. Check each task's `depends:` field, if any referenced task is not yet `[x]`, skip it and flag it as blocked
4. Execute all unblocked tasks, marking each `- [x]` when done
5. Report what was completed and what was blocked at the end of the session

Do not touch tasks tagged for other agents.

**Definition of done:** do not mark a task `- [x]` until (1) for code, the build/type-check passes; and (2) every doc describing the changed behaviour is updated.

**Anti-loop rule:** if an approach fails twice, change approach. If three approaches fail, stop: write what you tried, mark the task `- blocked: <reason>`, and move on. A documented dead end is a valid result.

**Output-to-file rule:** when a task names an output file, write the deliverable to that file. Do not print the artefact to chat and treat the task as done.

---

## Memory Convention

**At the end of each session:** create or update `MEMORY.md` in the current project folder. Include:

1. What was accomplished this session
2. Current state of the work
3. Concrete next steps
4. Gotchas, blockers, or decisions made

**At the start of every session:** check for `MEMORY.md`. Read it before touching any files.

A `MEMORY.md` template is at `templates/MEMORY.md`.

---

## Consistency and Versioning

`~/ai/` works best as a local git repository tracking harness files (config, agents, templates, not your work content). Commit harness file changes with a clear one-line message so you can roll back if something breaks.

---

## Writing Conventions

- [YOUR SPELLING PREFERENCE]
- No AI writing clichés: avoid "delve", em dash as a thought separator, "it's worth noting", "in conclusion"
- Write documentation for a peer, not a beginner: terse and practical
- Verify URLs before including them in documentation
