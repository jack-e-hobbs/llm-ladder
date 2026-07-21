![llm-ladder](assets/banner.svg)

Most tasks don't need Claude. Implementation, documentation, research, quick lookups, free models handle all of it. This harness routes those tasks to OpenCode and NVIDIA's free tier and reserves Claude for the work that actually benefits from it: architecture decisions, complex reasoning, strategic thinking.

The result: Claude credits go 5–10× further without sacrificing quality where it matters.

**New here?** Clone the repo, then follow the guide [`QUICKSTART.md`](QUICKSTART.md) using any AI tool: it will walk you through setup and fill in your config interactively.

---

## Before you start

Three things you need before the setup steps below:

- **OpenCode** — the routing layer, required regardless of editor. Install it as a [VS Code extension](https://marketplace.visualstudio.com/items?itemName=opencode-ai.opencode) (needs VSCode) or as a [standalone CLI](https://opencode.ai/docs) (no VSCode needed — just run `opencode` in your terminal).
- **Git** — [download here](https://git-scm.com/downloads). Used to clone this repo.
- **A terminal** — Mac and Linux have one built in (Terminal.app or iTerm). Windows: use Git Bash (installed with Git above) or WSL.

---

## Which setup?

Two ways to run this. Pick the one that matches your situation.

| | **Setup A** | **Setup B** |
|---|---|---|
| **Claude access** | OpenRouter API key | Your existing subscription (work or personal) |
| **Everything runs in** | OpenCode only | OpenCode + Claude side by side |
| **Cost** | Pay-per-use (very low) | $0 to run Claude |
| **Best if** | You want one tool | Your employer pays for Claude |

The underlying workflow. BRIEF → PLAN → Delegate, is identical in both setups. The only difference is which tool you use for the Claude-tier tasks.

- [Jump to Setup A →](#setup-a-api-key-route)
- [Jump to Setup B →](#setup-b-employer-claude-route)

**Using Claude in browser, ChatGPT, or Gemini as your Claude-tier tool?** Paste [`AGENT-SETUP.md`](AGENT-SETUP.md) into it as your first message: it self-configures the AI as a workflow participant.

---

## The Stack

| Layer | Tool | Cost |
|-------|------|------|
| Shell | OpenCode (VS Code extension) | Free |
| Free models | NVIDIA API (DeepSeek, Kimi K2.6, Nemotron, MiMo) | Free |
| Fast models | Groq (Llama 3.3 70B, Llama 4 Scout) | Free |
| Review model | OpenRouter → Gemini 2.5 Pro | 50 req/day free |
| Claude | OpenRouter → Claude Haiku / Sonnet | Pay per use (Setup A) |

NVIDIA's free tier gives you 100+ models with generous rate limits. You'll use it for implementation, documentation, and research, the high-volume work. Groq's LPU hardware backs `/fast`, `/research`, and `/write` for speed, with an NVIDIA model commented into each agent file as a fallback if that free tier ever disappears. OpenRouter gives you access to Claude by the token and Gemini's free daily quota.

---

## The Escalation Ladder

Stop at the first rung that's good enough:

| Command | Model | Cost | Use for |
|---------|-------|------|---------|
| `/plan` | Nemotron 3 Ultra (OpenCode Zen) | Free | Break any task into a delegatable PLAN.md |
| `/code` | Big Pickle (OpenCode Zen) | Free | Implementation: strong, complete code |
| `/write` | Llama 3.3 70B (Groq) | Free | Documentation, READMEs, comments |
| `/research` | Llama 4 Scout (Groq) | Free | Web research, option comparison |
| `/fast` | Llama 3.3 70B (Groq) | Free | Quick lookups, factual questions |
| `/flash` | DeepSeek V4 Flash (NVIDIA) | Free | Fast coding fallback |
| `/analyse` | Gemini 2.5 Pro (OpenRouter) | 50/day free | Code review, large codebase analysis |
| `/haiku` | Claude Haiku (OpenRouter) | Paid (cheap) | Claude quality for simpler paid tasks |
| `/claude` | Claude Sonnet (OpenRouter) | Paid | Hard problems that need top-tier reasoning |
| `/architect` | Claude Sonnet (OpenRouter) | Paid | Complex architecture, high-stakes planning |

Most days cost $0. Claude credits last weeks, not days.

---

## The Workflow: BRIEF → PLAN → Delegate

The key mechanism is that each agent self-identifies its tasks from a shared PLAN.md. You never copy-paste between models.

```
1. Fill in BRIEF.md
   What to build, context, requirements.

2. Run /plan
   Free model reads the brief and produces PLAN.md
   with tasks tagged [coder], [researcher], [writer], [analyser].

3. Switch to the right command, agent reads PLAN.md automatically
   /code      → finds all [coder] tasks, executes, ticks them off
   /research  → finds all [researcher] tasks, executes, ticks them off
   /write     → finds all [writer] tasks, executes, ticks them off
   /analyse   → finds all [analyser] tasks, executes, ticks them off

4. End of session: /memory
   Agent writes MEMORY.md so next session picks up without re-explaining.
```

No context-switching overhead. No copy-pasting. Each model only sees the work it needs to do.

---

## The Boardroom

For strategic decisions, new projects, pricing, scope calls, anything you might regret, there's a structured advisory system that runs entirely on Claude.

Five advisors with distinct worldviews (client advocate, quality skeptic, commercial realist, compliance voice, contrarian) read a decision brief you write, respond in character, then argue with each other. You get the pushback before you commit.

See `boardroom/BOARDROOM.md` for how to run a session.

---

## Setup A: API Key Route

Everything runs inside OpenCode. Free models handle the volume; Claude comes in via OpenRouter when you hit something that actually needs it.

### 1. Install OpenCode

Install the [OpenCode VS Code extension](https://marketplace.visualstudio.com/items?itemName=opencode-ai.opencode) or follow the [OpenCode docs](https://opencode.ai/docs).

### 2. Get a free NVIDIA API key

Go to [build.nvidia.com](https://build.nvidia.com), sign up, and grab a free API key. This gives you access to 100+ models with generous free rate limits.

In OpenCode: `/connect` → NVIDIA → paste your key.

### 3. Get a free Groq API key

Go to [console.groq.com](https://console.groq.com), sign up, and grab a free API key. Groq's LPU hardware makes it the fastest option for `/fast`, `/research`, and `/write`, on a generous free tier.

In OpenCode: `/connect` → Groq → paste your key.

If Groq ever pulls its free tier, each of those agent files has a commented-out NVIDIA fallback model in its frontmatter, uncomment it and delete the Groq line.

### 4. Get an OpenRouter key

Go to [openrouter.ai](https://openrouter.ai), create an account, add $10–20 in credits. This covers Claude access (Haiku is very cheap; Sonnet goes further than you'd expect when you're only using it for hard tasks).

In OpenCode: `/connect` → OpenRouter → paste your key.

### 5. Clone this repo

```bash
git clone https://github.com/jack-e-hobbs/llm-ladder.git ~/llm-ladder
cd ~/llm-ladder
```

Copy `opencode.json` to your workspace root (or merge with an existing config). Copy `.opencode/agents/` to your workspace, agent definitions are included in this repo, one file per slash command.

### 6. Personalise AI.md

Open `AI.md` and fill in your name, role, domain, preferred tech stack, and writing conventions. Every agent reads this at the start of each session, it's the shared context layer.

### 7. Optional: add a Tavily key for research

[Tavily](https://tavily.com) gives the researcher agent web search access. Free tier is generous. Set `TAVILY_API_KEY` in your environment and it works automatically.

---

## Setup B: Employer Claude Route

You have Claude through work (or a personal subscription you're not paying for out of your coding budget). OpenCode handles the free-model grunt work. Claude handles the thinking. MEMORY.md and git are the bridge between the two.

**Why this works:** both tools see the same workspace, the same PLAN.md, the same MEMORY.md. Claude produces a plan → you commit it → OpenCode picks it up and executes. OpenCode produces code → you commit it → Claude reviews and continues.

### The two-tool rhythm

```
┌─────────────────────────────────┐     ┌──────────────────────────────────┐
│  Claude (your subscription)     │     │  OpenCode (free models)          │
│─────────────────────────────────│     │──────────────────────────────────│
│  • Write BRIEF.md               │     │  • /plan  → build PLAN.md        │
│  • Strategic decisions          │     │  • /code  → implement tasks      │
│  • Architecture review          │     │  • /write → write docs           │
│  • Boardroom sessions           │     │  • /research → explore options   │
│  • Review OpenCode output       │     │  • /analyse → code review        │
│  • Write MEMORY.md              │     │  • /memory → session handover    │
└─────────────────────────────────┘     └──────────────────────────────────┘
                        ↕  git + MEMORY.md  ↕
```

### Session flow

**Start in Claude:**
1. Fill in `BRIEF.md`, what you're building and why
2. Ask Claude to produce `PLAN.md` from the brief, with tasks tagged by role
3. `git add -A && git commit -m "plan: [feature name]"`

**Switch to OpenCode:**
4. `/code`, picks up all `[coder]` tasks, executes, ticks them off
5. `/write`, picks up all `[writer]` tasks
6. `/analyse`, code review pass
7. `git add -A && git commit -m "impl: [feature name]"`

**Back in Claude:**
8. Review the diff and OpenCode's output
9. Make any high-level adjustments
10. Ask Claude to update `MEMORY.md` with what was done and what's next

Next session starts in Step 1 with full context, no re-explaining.

### 1. Install OpenCode

Install the [OpenCode VS Code extension](https://marketplace.visualstudio.com/items?itemName=opencode-ai.opencode) or follow the [OpenCode docs](https://opencode.ai/docs).

### 2. Get a free NVIDIA API key

Go to [build.nvidia.com](https://build.nvidia.com), sign up, and grab a free API key.

In OpenCode: `/connect` → NVIDIA → paste your key.

### 3. Clone this repo

```bash
git clone https://github.com/jack-e-hobbs/llm-ladder.git ~/llm-ladder
cd ~/llm-ladder
```

Copy `opencode.json` to your workspace root. Copy `.opencode/agents/` to your workspace, agent definitions are included in this repo.

### 4. Personalise AI.md

Open `AI.md` and fill in your name, role, domain, and tech preferences. Both Claude and OpenCode agents benefit from this. Claude reads it when you share the file; OpenCode agents load it automatically.

### 5. Optional: add a Tavily key for research

[Tavily](https://tavily.com) gives OpenCode's researcher agent web search access. Set `TAVILY_API_KEY` in your environment.

---

## Adding Your Own Agents

Agent definitions live in `.opencode/agents/`, one `.md` file per agent. The frontmatter specifies the model; the body is the system prompt.

```markdown
---
description: What this agent does
model: nvidia/moonshotai/kimi-k2.6
intelligence: medium
---

You are a specialist in [your domain]...
```

Add a matching command to `opencode.json`:

```json
"mycommand": {
  "template": "$ARGUMENTS",
  "description": "Short description",
  "agent": "my-agent-filename"
}
```

Then `/mycommand do the thing` routes to your agent on the model you specified.

---

## Folder Layout

```
~/your-workspace/
├── opencode.json        # Model routing, commands, MCPs
├── AI.md                # Shared context, every agent reads this
├── .opencode/agents/    # Agent definitions, one .md per agent
├── boardroom/           # Strategic advisory system
├── templates/           # BRIEF, PLAN, MEMORY, PROJECT-CONTEXT starters
└── your-projects/       # Your actual work
    ├── BRIEF.md         # What to build
    ├── PLAN.md          # Role-tagged task list (produced by /plan or Claude)
    └── MEMORY.md        # Session handover (produced by /memory or Claude)
```

---

## Why OpenCode

OpenCode is a VS Code extension that gives you a chat interface with full tool access (file read/write, shell, MCP servers) but lets you route different slash commands to different models. That routing layer is the whole trick, it's what makes a `/code` command hit DeepSeek while `/architect` hits Claude Sonnet, without you doing anything differently.

It's also entirely local: your API keys never leave your machine.

---

Built by [Jack Hobbs](https://jackhobbs.dev), digital analytics and martech consultant.
