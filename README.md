# skills

Personal Claude skills for development, architecture and code quality, packaged as a plugin marketplace.

## Install

**claude.ai / Claude Desktop / Cowork**

Customize > Plugins > Add > Add marketplace > `gabrielgomeslira/skills`, install `dev` and turn on **Sync automatically**.

**Claude Code**

Signed in with the same account, the plugin syncs automatically. Or install it directly:

```
/plugin marketplace add gabrielgomeslira/skills
/plugin install dev@skills
```

Skills are called as `/dev:<skill>`, or load automatically when relevant.

## Skills

| Skill | Description |
|---|---|
| `karpathy-guidelines` | Rules against silent assumptions, overengineering and unrelated edits |
| `brainstorming` | Turn an idea into an approved design before coding |
| `grill-me` | Stress-test a plan with relentless questions |
| `writing-plans` | Break a spec into small, verifiable implementation tasks |
| `handoff` | Summarize a session to continue elsewhere |
| `tdd` | RED-GREEN-REFACTOR test-driven development |
| `systematic-debugging` | Find the root cause before fixing |
| `verification-before-completion` | Prove it works before saying it's done |
| `code-review` | Structured review grouped by severity |
| `adr` | Architecture Decision Records (MADR) |
| `architecture-review` | Audit structure, coupling and hotspots |
| `api-design` | Design and review REST APIs / OpenAPI |
| `ddd-modeling` | Bounded contexts, aggregates and domain events |
| `tech-debt` | Find, prioritize and track technical debt |
| `project-realign` | Realign a pivoted project: status report, ADR cleanup, leftover removal plan |
| `security-review` | OWASP-based security checklist |
| `db-migrations` | Safe production schema migrations |
| `conventional-commits` | Commit messages and PR descriptions |

## Structure

```
.claude-plugin/marketplace.json
plugins/dev/
  .claude-plugin/plugin.json
  skills/<skill>/SKILL.md
```

To add a skill, create `plugins/dev/skills/<name>/SKILL.md` and push.
