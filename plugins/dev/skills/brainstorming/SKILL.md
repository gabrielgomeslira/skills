---
name: brainstorming
description: Turn a rough idea into an approved design through structured questions before any code is written. Use when the user wants to build a new feature, product, component or system and the requirements are not yet fully defined.
---

# Brainstorming

Goal: reach a design the user has explicitly approved. Do not write implementation code during this skill.

## Process

### 1. Understand the context
- Read the relevant parts of the codebase, docs and recent commits first.
- Summarize in 2-3 sentences what exists today and what the user seems to want.

### 2. Ask questions, one at a time
- Ask a single question per message. Prefer multiple choice when possible.
- Cover, in roughly this order: purpose and users, scope (what is explicitly out), constraints (performance, deadlines, stack), success criteria, edge cases.
- Stop asking when you could explain the feature to another engineer without guessing.

### 3. Propose approaches
- Present 2-3 different approaches with trade-offs (complexity, risk, time, extensibility).
- Recommend one and explain why. Apply YAGNI: cut anything not required for the stated goal.

### 4. Present the design in sections
Present the design in small sections (200-300 words each) and confirm each before moving on:
- Architecture and main components
- Data model and data flow
- Interfaces / APIs
- Error handling
- Testing strategy

Go back and revise whenever the user disagrees. Changing course here is cheap.

### 5. Write it down
- Save the approved design to `docs/designs/YYYY-MM-DD-<topic>.md` (or the project's existing docs folder).
- Offer to continue with the `writing-plans` skill to turn it into an implementation plan.

## Rules

- Never start coding before the user approves the design.
- Never stack several questions in one message.
- Flag assumptions explicitly instead of filling gaps silently.
