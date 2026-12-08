---
description: Debug a problem step by step, from symptom to verified fix
argument-hint: <error message or description of the problem>
---

Fix this problem: $ARGUMENTS

Work in this order and don't skip ahead to guessing:
1. **Reproduce:** find or write a command or test that shows the problem. If you can't reproduce it, say so and ask for more detail.
2. **Locate:** trace from the symptom to the cause. Read the code and add temporary logging if needed.
3. **Explain:** state the root cause in one or two sentences before changing anything.
4. **Fix:** make the smallest change that fixes the cause, not just the symptom.
5. **Verify:** rerun the reproduction, plus the existing tests. Add a regression test if the project has tests.
6. **Clean up:** remove the temporary logging.

Report: cause, fix, and how it was verified.
