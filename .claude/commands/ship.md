---
description: Final checks, then commit and push the work
argument-hint: [commit message]
---

Ship the current work. Commit message hint: $ARGUMENTS

1. **Check:** run the project's tests, linter and build, whichever exist. If any fail, stop and report. Don't ship broken work.
2. **Inspect:** run `git status` and `git diff`. Make sure no secrets (.env, keys, tokens), large generated files or stray debug code are included. Update .gitignore if needed.
3. **Commit:** write a clear message: a short summary line, then bullet points of what changed and why. Use the hint above if one was given.
4. **Push:** push to the current branch. If you're on main/master and the project uses branches, ask first.
5. **Update STATE.md** and tick finished phases in ROADMAP.md.
6. Report: what was committed, where it was pushed, and the suggested next step.
