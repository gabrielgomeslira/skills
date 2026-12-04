---
name: project-realign
description: Realign a project that pivoted several times - define the current direction, audit docs, ADRs and code against it, find leftovers from old pivots and half-finished work, then produce a status report and a safe cleanup plan. Use when a project feels messy or inconsistent, docs or ADRs no longer make sense, after pivots or direction changes, or when the user asks to organize, realign or clean up a project.
---

# Project Realign

A project that pivoted carries layers of old intent: ADRs for decisions that no longer apply, docs describing features that were dropped, code from earlier directions, and half-built features. This skill separates **what the project is now** from **what is left over**, and plans the cleanup.

**Rules**
- Report first. Never delete, move or rewrite anything until the user approves the plan.
- Code is the source of truth for what the system *does*. The user is the source of truth for what the system *should be*. Docs are evidence, not truth.
- Every finding needs evidence: file path, line, command output or commit.
- Never rewrite history: ADRs are superseded or deprecated, not edited or deleted.

## Phase 1 - Define the current north star

Before auditing anything, ask the user (one question at a time; skip what they already answered):

1. In one or two sentences, what is this project **today**?
2. Who uses it and what are the 3-5 core features that must work?
3. What was explicitly dropped in previous pivots?
4. What is the current stack and architecture they intend to keep?
5. What is the next milestone (e.g. MVP, demo, launch)?

Also read the git history to understand the pivots:
```bash
git log --reverse --format='%ad %s' --date=short | head -50
git log --format='%ad %s' --date=short -60
git log --diff-filter=D --name-only --format='%ad %s' --date=short | head -80   # deleted files
```
Summarize the pivot timeline (date, what changed, evidence) and confirm the north star with the user. Save it as the opening section of the report.

## Phase 2 - Inventory

Collect everything that states intent or contains behavior:

- **Docs**: README, CLAUDE.md / AGENTS.md, `docs/**`, ADRs, roadmaps, TODO files, changelogs, wiki folders.
- **Decisions**: ADR folder (`docs/adr`, `doc/adr`, `docs/architecture/decisions`, `adr/`) and decisions hidden in docs or comments.
- **Code surface**: entry points, routes/endpoints, CLI commands, jobs/workers, modules/packages, feature flags.
- **Data**: migrations, schemas, models, seed files.
- **Dependencies and config**: package manifests, env vars (`.env.example`), Docker/compose, CI workflows, infra code.
- **Loose ends**: `grep -rn "TODO\|FIXME\|HACK\|XXX\|WIP"`, empty or stub functions, `NotImplemented`, skipped tests, commented-out blocks.
- **Branches**: `git branch -a --sort=-committerdate` and stale branches.

## Phase 3 - Classify

Compare each item against the north star and the actual code. Use exactly one status:

| Status | Meaning |
|---|---|
| ✅ ALIGNED | Matches the current direction and the code |
| ⚠️ STALE | Was true, now outdated (wrong paths, old stack, old names) |
| ❌ WRONG | Contradicts the code or the north star |
| 🧟 LEFTOVER | Belongs to an abandoned pivot (code, docs, deps, tables, env vars) |
| 🚧 INCOMPLETE | Still part of the current direction but unfinished |
| 🕳️ MISSING | The code does something important that no doc or ADR explains |
| ❓ UNCLEAR | Cannot decide without the user |

How to detect leftovers:
- Modules, routes or tables not reachable from any current entry point (search for imports/usages).
- Dependencies not imported anywhere.
- Env vars and config keys never read by the code.
- Features mentioned only in old commits or old docs and dropped per the north star.
- Files untouched since an earlier pivot while the rest of the code moved on (`git log -1 --format=%ad -- <path>`).

Confirm dead code with a usage search before calling it LEFTOVER. Dynamic loading, reflection and config-based wiring can hide usages: mark those ❓ instead.

## Phase 4 - Reconcile ADRs

For each ADR:

1. Is the decision still in effect in the code?
2. Does it fit the north star?

Then propose:
- **Keep** - still valid. Fix only factual errors (paths, names) if needed.
- **Supersede** - a different decision is now in place. Write a new ADR for the current decision and mark the old one `Status: superseded by NNNN` with one line explaining the pivot.
- **Deprecate** - no longer relevant and nothing replaced it (feature dropped). Mark `Status: deprecated` with the reason and date.
- **Contradiction** - two ADRs conflict: flag both and ask the user which holds.

Then list **missing ADRs**: significant decisions visible in the code (framework, database, auth, messaging, deployment, architecture style) with no record. Propose short ADRs for them, status `proposed`.

Rebuild the ADR index (`docs/adr/README.md`) with number, title, status and date. If the `adr` skill is available, follow its template.

## Phase 5 - Report

Write `docs/project-status.md`:

```markdown
# Project Status - YYYY-MM-DD

## North star
What the project is now, users, core features, next milestone.

## Pivot history
| Date | Change | Evidence |

## Health summary
Counts per status (aligned / stale / wrong / leftover / incomplete / missing / unclear).

## Core features
| Feature | Status | Where | Notes |
(one row per core feature from the north star: done / partial / missing)

## Findings
### ❌ Wrong / ⚠️ Stale docs
| Doc | Claim | Reality (evidence) | Action |

### 🧟 Leftovers from old pivots
| Item | Type (code/doc/dep/table/env) | Evidence it is unused | Action |

### 🚧 Incomplete work
| Item | Where | What is missing | Keep / finish / drop? |

### 🕳️ Undocumented behavior

### ADR reconciliation
| ADR | Current status | Proposed | Reason |

### ❓ Questions for the user
```

Present the summary in chat and ask the user to answer the ❓ questions and confirm the actions.

## Phase 6 - Cleanup plan

After the user approves, write `docs/plans/YYYY-MM-DD-realign.md` with small, reversible steps, in this order:

1. **Docs and decisions** (no behavior change): README rewritten to match the north star, ADRs superseded/deprecated, new ADRs, CLAUDE.md updated.
2. **Remove leftovers**: one commit per area (e.g. `chore: remove unused payments module from v1 pivot`). Run build and tests after each. Data removal (tables, columns) goes through a separate migration plan, never in the same step as code removal.
3. **Dependencies and config**: remove unused packages, env vars, CI jobs.
4. **Finish or drop incomplete work**: each item becomes a task, or an explicit removal, per the user's decision.
5. **Guardrails**: a short "Project conventions" section in CLAUDE.md so future sessions follow the current direction.

Each step lists files, the command that verifies it, and a commit message. Prefer doing this on a dedicated branch (`chore/realign`). Execute only with the user's go-ahead, step by step or in small batches, and verify before each commit.
