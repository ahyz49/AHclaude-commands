---
description: Write and run tests for an area of the code
argument-hint: <file, feature or "changed">
---

Add tests for: $ARGUMENTS ("changed" or empty means the uncommitted changes)

1. Find the project's existing test setup and follow its conventions. If there is none, propose the standard tool for this stack and set it up after the user agrees.
2. Cover the normal case, edge cases (empty, large, invalid input) and at least one failure path.
3. Run the tests. If one fails, work out whether the test or the code is wrong. Fix the test if it's the test. If it's a real bug in the code, report it and ask before changing the code.
4. Report: tests added, pass/fail results, and any bugs found.
