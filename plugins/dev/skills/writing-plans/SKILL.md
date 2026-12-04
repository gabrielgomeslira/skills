---
name: writing-plans
description: Turn an approved design or spec into a detailed, step-by-step implementation plan with small tasks, exact files and verification for each step. Use when there is a spec or clear requirements for a multi-step change, before touching code.
---

# Writing Plans

Write the plan as if the person executing it is a capable engineer who knows nothing about this codebase. They should never need to guess.

## Before writing

- Read the design/spec and the code areas that will change.
- Identify existing patterns, test setup and commands (build, test, lint) to reuse.

## Plan format

Save to `docs/plans/YYYY-MM-DD-<feature>.md`:

```markdown
# <Feature> Implementation Plan

**Goal:** one sentence
**Approach:** 2-3 sentences on the architecture
**Out of scope:** bullet list

## Task 1: <name>

**Files:**
- Create: `path/to/new_file.ext`
- Modify: `path/to/existing.ext` (function `foo`)
- Test: `path/to/test_file.ext`

**Steps:**
1. Write the failing test: <what it asserts>
2. Run `<test command>` -> expect failure: <why>
3. Implement: <precise description, include code for anything non-obvious>
4. Run `<test command>` -> expect pass
5. Commit: `feat: <message>`

## Task 2: ...
```

## Rules

- Tasks are small: each one is 2-15 minutes of work and leaves the code in a working state.
- Every task has a verification step with an exact command and expected result.
- Order tasks so each builds on the previous; put risky or uncertain work early.
- Follow TDD where tests are practical (see the `tdd` skill).
- Prefer DRY and YAGNI: no tasks for features nobody asked for.
- End with a final task that runs the full test suite, lint and type checks.

## After writing

Ask the user to review the plan. Offer two ways to execute it: task by task with a check-in after each, or in batches of 3 tasks with a summary between batches.
