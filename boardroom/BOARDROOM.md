# Running a Board Session

The boardroom is a structured way to pressure-test a decision before you commit to it. Run it in Claude Code or your preferred AI chat tool. The advisors here are critics, they challenge your thinking, not build things.

**When to use it**
- Scoping a new project or engagement (what to include, what to price, what to decline)
- Deciding whether to invest in a new capability, tool, or service offering
- Evaluating a strategic choice with real trade-offs
- Any time you're about to make a call you might regret and want pushback first

**When NOT to use it**
- Implementation decisions (use OpenCode + PLAN.md instead)
- Anything where you need an answer in under 5 minutes
- Tasks with a clear right answer (the board is for genuine dilemmas)

---

## Setup (one-time)

1. Read `ADVISORS.md` to understand each advisor's worldview, then customise them for your domain
2. Fill in `BOARD-CONTEXT.md` with your current situation, update it whenever your context changes significantly
3. Create a `decisions/` subfolder for session files

---

## Running a Session

### Step 1: Write a decision brief

Create a new file in `boardroom/decisions/` named `YYYY-MM-DD-[topic].md`.

Keep it under 300 words:

```
# Decision: [what you're deciding]

## Context
[one paragraph, what's happening, why this decision matters now]

## The question
[the specific thing you need to decide, as specific as possible]

## Options on the table
[two to four concrete options, not "do it vs. don't"]

## What I'm leaning toward
[your current instinct, be honest even if uncertain]

## What I'm worried about
[your main concern or the thing that's making this hard]
```

### Step 2: Invoke the board

Open your AI chat tool and prompt:

> I want to run a board session on [topic]. Read `boardroom/ADVISORS.md`, `boardroom/BOARD-CONTEXT.md`, and `boardroom/decisions/[filename].md`.
>
> Round 1: have each advisor respond to the decision brief in character, their genuine reaction, concerns, and the question they'd want answered. Keep each response to 3–5 sentences.
>
> Round 2: after all five have spoken, have each advisor respond to one thing another advisor said, the point they most agree or disagree with. Then give me a synthesis: what did the board collectively surface that I should factor into my decision?

### Step 3: Use the output

The board doesn't decide for you. It surfaces angles you missed and stress-tests the reasoning you brought in. Common outputs:

- A concern you hadn't weighted highly enough
- A scope or commercial question you hadn't made explicit
- A hidden assumption nobody was questioning

Write your actual decision at the bottom of the decision brief file with a one-paragraph rationale.

---

## File structure

```
boardroom/
├── ADVISORS.md          # Who the advisors are, customise for your domain
├── BOARD-CONTEXT.md     # Your current situation, update regularly
├── BOARDROOM.md         # This file
└── decisions/           # One file per decision session
    └── YYYY-MM-DD-[topic].md
```

---

## Notes

- Keep decision files: they're useful to review when facing similar decisions later.
- You don't need all five advisors every time. If the decision is clearly commercial, you might just want Cass and Sam. Adjust the prompt accordingly.
- The two-round structure is deliberate: the first round surfaces independent views; the second creates productive friction between them.
