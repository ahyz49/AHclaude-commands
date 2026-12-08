---
description: Break a feature or roadmap phase into small, ordered tasks in PLANNING.md
argument-hint: <feature, or "phase 2">
---

Plan this work: $ARGUMENTS

1. Read PROJECT.md, ROADMAP.md and STATE.md if they exist, and look at the relevant code before planning.
2. If the request is ambiguous in a way that changes the plan, ask up to 3 questions first.
3. Write (or replace the matching section of) **PLANNING.md** with:
   - **Goal:** one sentence
   - **Tasks:** a numbered checklist (`- [ ]`). Each task should be small enough to finish and verify in one go, and should name:
     - what to change and which files
     - how to verify it (command to run, or what to check by hand)
   - **Risks / open questions**
4. Order tasks so the project works after each one.
5. Update STATE.md: Next step = task 1.
6. Show the task list and suggest `/execute`.

Do not write the code yet.
