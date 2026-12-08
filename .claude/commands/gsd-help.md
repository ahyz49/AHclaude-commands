---
description: List the project workflow commands and when to use each
---

Show the user this command list as a short, friendly guide. Then look at the current repository (does PROJECT.md, ROADMAP.md, PLANNING.md or STATE.md exist?) and recommend the single best next command.

**Starting out**
- `/new-project <idea>`: interview, then create PROJECT.md and ROADMAP.md
- `/explain`: get a tour of an existing codebase

**Daily loop**
- `/plan <feature>`: break a feature into small tasks in PLANNING.md
- `/execute`: do the next unchecked task, verify it, tick it off
- `/progress`: where the project stands and what's next

**Quality**
- `/test <area>`: write and run tests
- `/fix <problem>`: debug a problem step by step
- `/review`: review the current changes for bugs

**Wrapping up**
- `/ship`: final checks, commit and push
- `/pause`: save a handoff note in STATE.md
- `/resume`: pick up from STATE.md in a new session
