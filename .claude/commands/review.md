---
description: Review the current changes for bugs, security issues and mistakes
argument-hint: [branch, file, or empty for uncommitted changes]
---

Review: $ARGUMENTS (empty means uncommitted changes plus commits not yet pushed)

1. Read the diff, and read enough of the surrounding code to understand it.
2. Look for, in priority order:
   - bugs and logic errors (wrong conditions, missing cases, off-by-one, null or undefined)
   - security issues (secrets in code, injection, unchecked input, auth gaps)
   - things that will break: other callers, migrations, config
   - missing error handling or tests for risky code
   - leftover debug code, TODOs, commented-out code
3. Report each finding with file:line, what's wrong, and a concrete fix. Most important first.
4. Leave out style nitpicks unless they hide a real problem.
5. If nothing significant turns up, say so plainly.

Don't change any files. Ask whether the user wants the fixes applied.
