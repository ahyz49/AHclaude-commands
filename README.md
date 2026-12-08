# claude-commands

Personal Claude Code slash commands. Attach this repo to a session (or copy `.claude/commands/` into `~/.claude/commands/` locally), then type `/gsd-help`.

| Command | Purpose |
|---|---|
| `/gsd-help` | List commands and suggest the next step |
| `/new-project <idea>` | Interview, then create PROJECT.md / ROADMAP.md / STATE.md |
| `/explain [part]` | Tour of the codebase |
| `/plan <feature>` | Break work into tasks in PLANNING.md |
| `/execute [n\|all]` | Do the next task, verify it, tick it off |
| `/progress` | Status report and next step |
| `/test <area>` | Write and run tests |
| `/fix <problem>` | Debug step by step |
| `/review [target]` | Review changes for bugs and security issues |
| `/ship [message]` | Check, commit and push |
| `/pause` | Save a handoff note in STATE.md |
| `/resume` | Pick up from STATE.md |

Typical loop: `/new-project` → `/plan` → `/execute` (repeat) → `/review` → `/ship` → `/pause`.
