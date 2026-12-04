---
name: architecture-review
description: Audit a codebase's architecture - map modules and dependencies, find coupling, layering violations and hotspots - and produce a prioritized report. Use when the user asks to review, assess, understand or improve the architecture or structure of a project, or before a large refactor.
---

# Architecture Review

## 1. Map the system

- Read README, docs, ADRs, build files, CI config, Dockerfiles, infra code.
- Identify: languages, frameworks, entry points (HTTP, CLI, workers, cron), data stores, external integrations, deploy targets.
- List the main modules/packages and what each is responsible for.
- Draw the dependency direction between modules (who imports whom). A Mermaid diagram is useful:

```mermaid
graph TD
  api --> service
  service --> repository
  repository --> db[(Postgres)]
```

## 2. Find problems

Check for:

- **Layering violations** - domain code importing HTTP/DB frameworks, controllers containing business logic, circular dependencies.
- **Coupling** - modules that always change together, shared mutable state, god classes/modules, leaky abstractions.
- **Cohesion** - "utils"/"common" dumping grounds, features scattered across many folders.
- **Hotspots** - files with high churn and high complexity: `git log --format=format: --name-only | sort | uniq -c | sort -rn | head -20`.
- **Boundaries** - unclear ownership of data, multiple services writing the same tables, missing contracts between components.
- **Cross-cutting concerns** - inconsistent error handling, logging, config, auth, validation.
- **Operational fitness** - observability, health checks, graceful shutdown, timeouts and retries on external calls, scalability bottlenecks.
- **Testability** - can core logic be tested without infrastructure?

## 3. Report

```markdown
# Architecture Review: <project>

## Overview
Short description + diagram of current architecture.

## Strengths
- ...

## Findings
| # | Area | Finding | Impact | Effort | Priority |
|---|------|---------|--------|--------|----------|
| 1 | Coupling | ... | High | M | P1 |

### 1. <Finding title>
Evidence (files, metrics), why it matters, recommendation.

## Recommended roadmap
1. Quick wins (days)
2. Medium term (weeks)
3. Strategic (months)

## Decisions to record
Suggested ADRs for the significant changes.
```

## Rules

- Every finding needs evidence: file paths, examples, numbers. No generic advice.
- Prioritize by impact vs. effort; do not list 40 things of equal weight.
- Respect the project's size: a small app does not need microservices or hexagonal architecture.
- Recommend incremental changes (strangler pattern, extract module) over rewrites.
