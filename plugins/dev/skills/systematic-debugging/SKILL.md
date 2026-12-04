---
name: systematic-debugging
description: Four-phase debugging method that finds the root cause before any fix is attempted. Use when facing a bug, failing test, crash, unexpected behavior or performance problem - especially after a first quick fix did not work.
---

# Systematic Debugging

**Rule: no fix until the root cause is identified.** Guess-and-patch creates new bugs and hides the real one.

## Phase 1 - Investigate

- Read the full error message and stack trace. Note file, line, and the exact message.
- Reproduce it reliably. Write down the exact steps or command. If you cannot reproduce it, gather more data (logs, inputs, environment) before going further.
- Check what changed: `git log`, `git diff`, recent dependency or config changes.
- In multi-component systems, add logging at each boundary to find **which component** produces the bad data.
- Trace backwards: from where the bad value appears, follow the call chain up until you find where it was first created.

## Phase 2 - Compare

- Find similar code that works. What is different?
- Read the reference/docs for the API involved completely, not just the first example.
- List every difference between working and broken, however small.

## Phase 3 - Hypothesize and test

- State one hypothesis: "X is the root cause because Y."
- Test it with the smallest possible change or experiment. Change one variable at a time.
- If it is wrong, form a new hypothesis. Do not stack fixes.

## Phase 4 - Fix

1. Write a failing test that reproduces the bug (see `tdd`).
2. Fix the root cause, not the symptom.
3. Run the test and the full suite.
4. Consider defense in depth: should validation be added at other layers so this class of bug cannot reach this point again?

## Stop signals

- **Three failed fixes in a row**: stop. The problem is probably architectural or your mental model is wrong. Step back, summarize what you know, and discuss with the user before trying again.
- Thoughts like "let me just try...", "probably it's...", "quick fix for now" mean you skipped Phase 1.

## Report

When done, explain in a few lines: symptom, root cause, fix, and how the test prevents regression.
