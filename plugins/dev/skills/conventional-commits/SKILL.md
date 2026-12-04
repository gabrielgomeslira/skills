---
name: conventional-commits
description: Write commit messages following Conventional Commits and clear pull request descriptions. Use when committing changes, writing or fixing a commit message, squashing, or preparing a pull request title and description.
---

# Conventional Commits and PRs

## Commit format

```
<type>(<optional scope>): <subject>

<optional body>

<optional footer>
```

**Types**
- `feat` - new feature for the user
- `fix` - bug fix
- `refactor` - code change that neither fixes a bug nor adds a feature
- `perf` - performance improvement
- `test` - adding or fixing tests
- `docs` - documentation only
- `style` - formatting, no logic change
- `build` - build system or dependencies
- `ci` - CI configuration
- `chore` - maintenance that fits nothing above
- `revert` - reverts a previous commit

**Subject**
- Imperative mood: "add", not "added" or "adds"
- Lowercase, no period, max ~72 characters
- Says what changes, not how: `fix(auth): reject expired refresh tokens`

**Body** (when the change is not obvious)
- Explain **why** and the context, wrapped at ~72 characters
- Mention trade-offs or side effects

**Breaking changes**
- Add `!` after the type/scope: `feat(api)!: remove v1 orders endpoint`
- And a footer: `BREAKING CHANGE: <what breaks and how to migrate>`

**Footers**: `Refs: #123`, `Closes: #456`

## Workflow

1. Run `git status` and `git diff --staged` to see exactly what is being committed.
2. If the staged changes mix unrelated concerns, suggest splitting into separate commits.
3. Match the scope names already used in `git log --oneline -20`.
4. Write the message; use a body when the reason is not obvious from the subject.
5. Do not add any author or tool attribution lines unless the user asks.

## Pull request description

```markdown
## What
Short summary of the change.

## Why
Problem or motivation, link to issue.

## How
Key implementation decisions, anything non-obvious.

## Testing
How it was verified (commands, screenshots, manual steps).

## Notes
Breaking changes, migrations, follow-ups, rollout steps.
```

PR title follows the same `type(scope): subject` format.
