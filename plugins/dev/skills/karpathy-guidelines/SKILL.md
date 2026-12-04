---
name: karpathy-guidelines
description: Behavioral rules that prevent common LLM coding mistakes - silent assumptions, overengineering, unrelated edits and vague goals. Use whenever writing, modifying, reviewing or refactoring code.
---

# Coding Guidelines

Four rules that keep changes small, correct and easy to review. They favor caution over speed; for trivial one-line tasks, use judgment.

## 1. Think before coding

- State your assumptions out loud before implementing. If you are unsure, ask.
- If the request can be read more than one way, list the readings and let the user pick. Never choose silently.
- If a simpler approach exists than the one requested, say so before doing the requested one.
- When something is confusing, stop and name exactly what is unclear.

## 2. Simplicity first

- Write the minimum code that solves the actual problem.
- No speculative features, no "future-proof" config flags, no abstractions for code used once.
- No error handling for situations that cannot happen.
- If 200 lines could be 50, rewrite it.
- Check: would a senior engineer call this overcomplicated? If yes, simplify.

## 3. Surgical changes

- Touch only the lines needed for the task.
- Do not reformat, rename or "clean up" unrelated code in the same change.
- Match the existing style and patterns of the file, even if you would do it differently.
- If you notice an unrelated problem, mention it instead of fixing it.

## 4. Goal-driven execution

Turn every task into a verifiable goal before starting:

| Vague request | Verifiable goal |
|---|---|
| "Fix the bug" | Write a test that reproduces it, then make it pass |
| "Add validation" | Write tests for invalid inputs, then make them pass |
| "Refactor X" | Tests pass before and after, behavior unchanged |
| "Make it faster" | Measure baseline, set a target, measure again |

For multi-step work, write a short plan where each step has its own check:

```
1. <step> -> verify: <command or observation>
2. <step> -> verify: <command or observation>
```

Strong success criteria let you work independently. Weak ones ("make it work") force constant back-and-forth.
