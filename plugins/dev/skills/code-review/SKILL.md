---
name: code-review
description: Structured code review of a diff, branch or pull request, with findings grouped by severity and concrete fixes. Use when the user asks to review code, a PR, a branch or recent changes, or before merging.
---

# Code Review

## Scope

- Default to the current branch vs. its base: `git diff <base>...HEAD`. If the user points to a PR, files or commits, review those.
- Read the PR description, linked issue or plan first to know what the change is supposed to do.
- Read surrounding code, not just the diff lines, to judge fit.

## What to check (in priority order)

1. **Correctness** - Does it do what it claims? Edge cases: empty, null, large inputs, concurrency, timezones, off-by-one, error paths.
2. **Security** - input validation, authz checks, injection, secrets, sensitive data in logs (see `security-review` for depth).
3. **Data and compatibility** - migrations, breaking API changes, backwards compatibility, idempotency.
4. **Tests** - Do tests cover the new behavior and the failure modes? Would they fail if the code were wrong?
5. **Design** - right place for the logic, coupling, duplication, names that describe intent, functions doing one thing.
6. **Performance** - N+1 queries, unbounded loops or memory, missing indexes, unnecessary work in hot paths.
7. **Readability** - would a new teammate understand it? Comments explain why, not what.
8. **Consistency** - follows existing patterns and conventions of the codebase.

## Output format

```markdown
## Summary
One paragraph: what the change does and overall assessment.

## Critical (must fix before merge)
- `path/file.ext:42` - problem. Why it matters. Suggested fix.

## Important (should fix)
- ...

## Minor / nits
- ...

## Good
- Things done well worth keeping.

## Verdict
Approve / Approve with changes / Request changes
```

## Rules

- Every finding points to a file and line and says **why** it matters, with a concrete suggestion.
- Do not invent problems to fill sections; empty sections are fine.
- Separate facts from opinions. Mark style preferences as nits.
- When receiving review feedback yourself: verify each point technically before applying it, and push back with reasons when a suggestion is wrong.
