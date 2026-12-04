---
name: handoff
description: Compress the current session into a markdown handoff document so the work can continue in a fresh session, on another device, or with another agent or person. Use when the user says "handoff", the context is getting long, or work must pause and resume later.
---

# Handoff

Write a document that lets someone with zero context continue the work in under 5 minutes.

## Where to save

`docs/handoffs/YYYY-MM-DD-HHMM-<topic>.md` in the project, unless the user asks for another location. If the project should not track these, suggest adding the folder to `.gitignore`.

## Template

```markdown
# Handoff: <topic>

## Goal
What we are trying to achieve and why (2-3 sentences).

## Current state
- Branch: `<branch>` | Last commit: `<sha> <message>`
- What works now
- What is broken or incomplete

## Done in this session
- <change> (`path/to/file`)

## Decisions and why
- <decision> - <reason>. Rejected: <alternative> because <reason>.

## Next steps
1. <exact next action, with file and command>
2. ...

## Gotchas
- Things that wasted time, non-obvious behavior, commands that must run first, env vars needed.

## Useful commands
- Run tests: `<cmd>`
- Start app: `<cmd>`

## Open questions
- <question for the user or team>
```

## Rules

- Be concrete: file paths, function names, exact commands, error messages.
- Record **why**, not only what. Decisions without reasons get reversed.
- Do not paste large code blocks; point to files and line ranges.
- Run `git status` and `git log -5 --oneline` to fill in the state accurately.
- Mention uncommitted changes explicitly.
- After saving, print the path and a one-line prompt the user can paste into the new session, e.g. `Read docs/handoffs/<file>.md and continue from "Next steps".`
