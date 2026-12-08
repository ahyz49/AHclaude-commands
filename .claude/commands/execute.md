---
description: Do the next unchecked task from PLANNING.md, verify it and tick it off
argument-hint: [task number, or "all"]
---

Execute tasks from PLANNING.md. Argument: $ARGUMENTS
- empty → do the next unchecked task only
- a number → do that task
- "all" → do the remaining tasks one after another, stopping at the first failure

For each task:
1. Re-read the task and the files it touches.
2. Make the change. Keep it focused on this task. Note any unrelated problem you spot instead of fixing it.
3. Verify it the way the task says (run the tests, build or command). If verification fails, fix it. If you still can't after a couple of tries, stop and explain.
4. Tick the task off in PLANNING.md (`- [x]`) and add a one-line note of anything surprising.
5. Update STATE.md (Last done / Next step).

Finish with: what changed, how it was verified, and what's next. Don't commit, since `/ship` does that.
