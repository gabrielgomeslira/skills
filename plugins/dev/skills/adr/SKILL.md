---
name: adr
description: Create, update, supersede and look up Architecture Decision Records (ADRs) in MADR format. Use when an architectural or technology decision is being made or discussed (framework, database, pattern, integration, infrastructure), or when the user mentions ADR or decision records.
---

# Architecture Decision Records

An ADR captures **why** the system is the way it is, so future people do not undo good decisions or repeat bad ones.

## When to write one

Write an ADR for decisions that are hard to reverse or affect many parts of the system: framework or language choice, database or storage, service boundaries, communication style (sync/async, REST/gRPC/events), auth approach, major library adoption, deployment model.

Skip it for small implementation details, routine maintenance, or easily reversible choices.

## Location and numbering

1. Look for an existing folder: `docs/adr/`, `doc/adr/`, `docs/architecture/decisions/`, `adr/`. Use it if found; otherwise create `docs/adr/`.
2. Files are `NNNN-short-kebab-title.md`, numbered sequentially (`0001`, `0002`, ...).
3. Keep an index in `docs/adr/README.md` with number, title, status and date.

## Template (MADR)

```markdown
# NNNN. <Decision title as a short statement>

- Status: proposed | accepted | deprecated | superseded by [NNNN](NNNN-title.md)
- Date: YYYY-MM-DD
- Deciders: <names or roles>

## Context and problem
What forces are at play? What problem are we solving? Include constraints (scale, team, budget, deadlines).

## Decision drivers
- <driver 1>
- <driver 2>

## Options considered
1. <Option A>
2. <Option B>
3. <Option C>

## Decision
Chosen option: **<Option>**, because <justification tied to the drivers>.

## Consequences
- Positive: ...
- Negative / trade-offs accepted: ...
- Follow-up work: ...

## Pros and cons of the options
### <Option A>
- Good, because ...
- Bad, because ...

## Validation
How we will know the decision works (metrics, review date, fitness function).

## Links
Related ADRs, issues, RFCs, docs.
```

## Workflow

- **New decision**: gather context from the user and codebase, list at least 2 real options, fill the template, set status `proposed` until the user confirms.
- **Changing a decision**: never edit an accepted ADR's decision. Write a new ADR and mark the old one `superseded by NNNN`.
- **Looking up**: when the user asks why something is built a certain way, search the ADR folder first and cite the record.
- Keep each ADR short (one to two pages). Link out for detail.
