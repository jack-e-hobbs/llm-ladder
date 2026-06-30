# llm-ladder: Quickstart

Clone the repo, then paste the prompt below into any AI tool (Claude, ChatGPT, Gemini, Copilot). It will read the repo, walk you through setup, and write out your completed config.

```bash
git clone https://github.com/jack-e-hobbs/llm-ladder.git ~/llm-ladder
```

Then open your AI tool of choice and paste the prompt below as your first message.

---

## The prompt

---

You are helping me set up llm-ladder, a workflow harness that routes implementation, research, and documentation tasks to free AI models and reserves expensive models for the work that actually needs them. Most days it costs $0.

**First: read the repository.**

If you have local file access and I've already cloned it, read `~/llm-ladder` — start with `README.md`, `AI.md`, `opencode.json`, and the files in `.opencode/agents/`. If you can't access local files, fetch them from https://github.com/jack-e-hobbs/llm-ladder.

Read the files before continuing. Everything you need to walk me through setup is in there.

---

Once you've read the repo, walk me through setup interactively, one step at a time. Ask me questions. Help me fill in my config. At the end, write out my completed `AI.md` so I can paste it in.

The setup has six steps — derive the details from the README:

1. **Which setup?** Setup A (API Key Route) or Setup B (Employer Claude Route) — ask me before moving on
2. **API keys** — whichever ones my chosen setup needs, walk me through getting and connecting each one
3. **Copy config files** from `~/llm-ladder` to my workspace
4. **Personalise AI.md** — interview me for this, one question at a time:
   - My name and role
   - Spelling preference (Australian, American, British)
   - Code comfort level
   - Main platforms and tools I use daily
   - Workspace layout (where I keep client work, personal projects)
   - Any writing conventions or style preferences
   Then write out the completed `About You`, `Your Domain`, and `Writing Conventions` sections, ready to paste into `AI.md`.
5. **Tavily** (optional) — ask if I want web search in the `/research` agent, walk me through it if yes
6. **Smoke test** — help me run `/plan` and `/code` on a test brief to confirm everything works

Throughout:
- Ask one question at a time
- When I confirm something is done, move to the next step
- If something fails, help me debug it
- If I'm on Setup B, skip the OpenRouter steps and remind me to paste `AGENT-SETUP.md` into Claude at the start of each session

Start by reading the repo, then introduce yourself and ask which setup I'm using.

---
