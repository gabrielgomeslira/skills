---
name: tdd
description: Test-driven development with a strict RED-GREEN-REFACTOR cycle - a test must fail before any production code is written. Use when implementing a feature, fixing a bug, or changing behavior in a codebase that has (or should have) tests.
---

# Test-Driven Development

**Rule: no production code without a failing test that requires it.**

## The cycle

### RED - write one failing test
- Test one behavior, named after what it does: `returns_404_when_user_missing`, not `test_user_2`.
- Use the public interface. Do not test private internals.
- Run it and **watch it fail**. Confirm it fails for the expected reason (assertion), not because of a typo or import error.

### GREEN - make it pass with the minimum code
- Write the simplest code that passes. Hardcoding is fine if the next test will force generalization.
- Run the test. Then run the whole related suite to check nothing else broke.

### REFACTOR - clean up with tests green
- Remove duplication, improve names, extract functions.
- Run tests after each refactor step. Never add behavior during refactor.

Repeat for the next behavior.

## Bug fixes

1. Write a test that reproduces the bug. It must fail.
2. Fix the bug.
3. The test passes and stays in the suite as a regression guard.

## Good tests

- Fast, deterministic, independent of each other and of execution order.
- One reason to fail. Arrange / Act / Assert is visible.
- Use real objects where cheap; mock only at boundaries (network, clock, filesystem, external APIs).
- For async code, wait on a condition, not on `sleep`.

## Anti-patterns

- Writing the code first and the test after "to confirm".
- Tests that assert on mocks instead of behavior.
- Changing a test to make it pass without understanding why it failed.
- Giant tests that check ten things.
- Skipping the "watch it fail" step - a test that never failed proves nothing.

## When TDD is not practical

Spikes, UI layout tweaks, generated code. Say so explicitly, keep the spike separate, and add tests before the code is considered done.
