---
description: Start a new project. Asks questions, then writes PROJECT.md and ROADMAP.md
argument-hint: <short project idea>
---

The user wants to start a new project: $ARGUMENTS

1. **Interview first.** Ask up to 6 short questions, all in one message, covering anything unclear:
   - who it is for and the problem it solves
   - must-have features for a first version
   - preferred tech stack (offer a sensible default if they have none)
   - where it will run or be deployed
   - anything explicitly out of scope
   Wait for the answers before writing anything.

2. **Write PROJECT.md** in the repo root with these sections: Goal, Users, Must-haves (v1), Out of scope, Tech stack, Decisions (with a date).

3. **Write ROADMAP.md** with 3–6 phases. Each phase gets a one-line goal and a "Done when" checklist. Phase 1 should give the smallest working version.

4. **Write STATE.md** with: Current phase, Last done, Next step.

5. Show a brief summary and suggest `/plan` for Phase 1.

If this is an empty repo, also set up the project skeleton for the chosen stack (with a .gitignore), but only after the user confirms the stack.
