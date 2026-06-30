# Plan: [Task Name]

## What We're Building

One paragraph. What this is and why.

## Tasks

Each agent reads this list, finds tasks tagged with its role, checks dependencies are met (marked `[x]`), then executes in order. Mark `[x]` when done.

- [ ] **[coder]** #1 
- [ ] **[coder]** #2 : depends: #1
- [ ] **[coder]** #3 : depends: #1, #2
- [ ] **[researcher]** #4 : depends: #1
- [ ] **[writer]** #5 : depends: #3
- [ ] **[analyser]** #6 Review the full implementation : depends: #3, #5

<!-- If the analyser finds blockers, it appends new [coder] tasks here, numbered sequentially. -->

## Notes

Decisions made during planning, constraints, or things to watch out for.
