---
name: tech-debt
description: Identify, classify and prioritize technical debt in a codebase, and keep a debt register with a payback plan. Use when the user asks about tech debt, code health, what to refactor first, cleanup planning, or when debt is discovered during other work.
---

# Tech Debt

## 1. Find it

Gather evidence from several sources:

- **Code markers**: `grep -rn "TODO\|FIXME\|HACK\|XXX" --include=<ext>`
- **Hotspots**: files with high churn - `git log --since="6 months ago" --format=format: --name-only | sort | uniq -c | sort -rn | head -20`. High churn + high complexity = top candidates.
- **Complexity**: very long files/functions, deep nesting, large classes.
- **Duplication**: copy-pasted logic across modules.
- **Dependencies**: outdated or deprecated packages, known vulnerabilities (`npm outdated`, `pip list --outdated`, `go list -u -m all`, audit tools).
- **Tests**: low coverage in critical paths, flaky tests, slow suites.
- **Build / CI / tooling**: slow pipelines, manual steps, missing lint or type checks.
- **Architecture**: layering violations, circular dependencies, wrong boundaries.
- **Docs and knowledge**: areas only one person understands.

## 2. Classify

For each item record:

- **Type**: code, design/architecture, test, dependency, infrastructure, documentation
- **Interest** (cost of leaving it): how often it slows work, causes bugs or incidents
- **Principal** (cost to fix): S / M / L / XL
- **Risk** if it is not fixed: low / medium / high

## 3. Prioritize

Score = interest x risk / principal. Put first:
1. Debt in hot, frequently changed code
2. Debt that causes incidents or security risk
3. Cheap fixes with high interest (quick wins)

Leave alone debt in stable code nobody touches.

## 4. Register

Keep `docs/tech-debt.md`:

```markdown
| ID | Item | Location | Type | Interest | Principal | Risk | Priority | Owner | Status |
|----|------|----------|------|----------|-----------|------|----------|-------|--------|
| TD-01 | Payment logic duplicated in 3 handlers | `src/payments/*` | code | High | M | High | P1 | - | open |
```

Each P1/P2 item gets a short section: problem, evidence, proposed fix, incremental steps.

## 5. Pay it back

- Prefer incremental refactors alongside feature work ("boy scout rule") over big-bang rewrites.
- Suggest a fixed budget (e.g. ~15-20% of each iteration) for the top items.
- Protect each refactor with tests first.
- When new debt is taken on deliberately, add it to the register with the reason.
