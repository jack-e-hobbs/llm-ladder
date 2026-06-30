# [PROJECT NAME]: Project Context

_This file is the living context/architecture doc for the project, what it is, how it works, and the current state. It is a complete context reset: a new session (or agent) reads this before touching anything._

_**Keep it in sync in the same commit as the code it describes** (per `AI.md`). Before finishing a chunk of work, grep this doc for the files/terms you changed to confirm it still matches reality. Stale context here lies to the next session._

---

## What this is

One paragraph: what the project does, who it's for, and why it exists.

---

## Tech stack

| Layer | Choice |
|---|---|
| Language / framework | |
| Hosting | |
| Key dependencies | |
| Data / storage | |

---

## Environment variables (in `.env.local` or equivalent)

```
KEY=            # what it's for; note if secret / never commit
```

State plainly what is required for the app to run, and any non-obvious gotchas.

---

## File structure

```
src/
  ...            # one-line note per significant file/dir, what it's responsible for
```

---

## Key architecture decisions

Short subsections for the decisions a newcomer would otherwise have to reverse-engineer, why this approach, what the trade-off was, what not to change.

### [Decision]

---

## What is fully working (do not change without reason)

- 

---

## Outstanding / known issues

What's incomplete, stubbed, or deliberately deferred, and why. Link to `PLAN.md` task numbers where relevant.

- 

---

## Setup tasks (owner: human)

Steps that aren't code, credentials, deploys, third-party access, approvals.

- 

---

## Notes

Anything else the next session needs: conventions, constraints, links to `BRIEF.md` / `PLAN.md` / `RESEARCH.md`.
