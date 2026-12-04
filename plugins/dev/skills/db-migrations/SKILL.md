---
name: db-migrations
description: Write and review database schema migrations for safety in production - locks, downtime, backwards compatibility, data backfills and rollback. Use when creating or reviewing a migration, changing a schema, adding indexes or columns, or renaming/dropping database objects.
---

# Safe Database Migrations

Assume the migration runs against a large production table while the old version of the app is still serving traffic.

## Dangerous patterns (mostly PostgreSQL / MySQL)

| Operation | Risk | Safer approach |
|---|---|---|
| `ADD COLUMN ... NOT NULL` without default on big table | Fails or rewrites table | Add nullable -> backfill in batches -> add constraint |
| Add column with volatile default | Table rewrite on older engines | Add without default, set default after, backfill |
| `CREATE INDEX` | Locks writes | Postgres: `CREATE INDEX CONCURRENTLY` (outside a transaction); MySQL: `ALGORITHM=INPLACE, LOCK=NONE` |
| Add foreign key | Validates whole table under lock | Postgres: add `NOT VALID`, then `VALIDATE CONSTRAINT` separately |
| Add `CHECK` / `NOT NULL` constraint | Full scan under lock | `NOT VALID` check, validate, then set `NOT NULL` |
| Rename column/table | Breaks running app version | Expand/contract (below) |
| Drop column/table | Breaks old app version, data loss | Stop using it in code first, deploy, then drop in a later release |
| Change column type | Table rewrite, lock | New column + dual write + backfill + switch |
| Large `UPDATE`/`DELETE` in one statement | Long locks, replication lag | Batch by primary key ranges (1k-10k rows) |

## Expand / contract pattern

For renames and type changes, split across deploys:
1. **Expand**: add the new column/table. App writes to both, reads old.
2. **Backfill**: copy existing data in batches.
3. **Switch**: app reads from new, still writes both.
4. **Contract**: stop writing old, then drop it in a later migration.

## Review checklist

- [ ] Compatible with the currently deployed app version (old code + new schema works)
- [ ] No long-held locks on large or hot tables; `lock_timeout` / `statement_timeout` set where supported
- [ ] Index creation is concurrent/online
- [ ] Backfills are batched, resumable and separate from schema changes
- [ ] Has a down/rollback migration, or explicitly documents why it is irreversible
- [ ] Destructive steps (drop, truncate) are in their own migration, after code no longer depends on them
- [ ] Tested against a copy of production-sized data or an estimate of row counts is given
- [ ] Migration and app deploy order is documented

## Output

For a review, list each issue with the problematic statement, the risk in production, and the rewritten safe version. For new migrations, include the deploy sequence when more than one step is needed.
