---
name: verification-before-completion
description: Require fresh evidence (build, types, lint, tests, diff review) before claiming any work is done, fixed or passing. Use before saying a task is complete, before committing, and before opening a pull request.
---

# Verification Before Completion

**Rule: never claim something works without having run the command that proves it, in this session, after the last change.**

"Should work", "looks correct" and "I fixed it" are not evidence.

## Checklist

Run what applies to the project and show the result:

1. **Build** - the project compiles / bundles without errors.
2. **Types** - type checker passes (`tsc --noEmit`, `mypy`, `go vet`, etc.).
3. **Lint / format** - linter passes with no new warnings.
4. **Tests** - the relevant tests pass, then the full suite. Report counts: `142 passed, 0 failed`.
5. **The original problem** - re-run the exact reproduction or scenario the user reported and confirm it now behaves correctly.
6. **Diff review** - read `git diff` end to end:
   - no debug prints, commented-out code, or TODOs left by you
   - no unrelated changes
   - no secrets or local paths
   - new code has tests

Find the right commands in the README, `package.json`, `Makefile`, CI config or similar. If a command does not exist, say so instead of skipping silently.

## Reporting

- Quote the actual output (or a short excerpt) of each check.
- If anything failed or could not be run, say so clearly and do **not** call the work done.
- If you only verified part of it (e.g. no way to test the UI), state exactly what was and was not verified.

## Red flags

- Claiming tests pass based on a run from before your last edit.
- Running only the single test you wrote.
- Saying "done" and listing verification as a suggested next step for the user.
