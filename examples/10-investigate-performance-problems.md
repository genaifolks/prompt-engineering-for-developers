# Investigate performance problems

**Your task:** The order list is slow under load. Find out where the delay comes from.

## Example input (PostgreSQL / distributed API)
```sql
SELECT id, created_at FROM orders
WHERE tenant_id = :tenant AND status = :status
ORDER BY created_at DESC, id DESC
LIMIT :size;
-- Supply index definitions and an estimated plan separately.
```

## Before: vague prompt
```text
Optimize the slow query.
```
**What's missing:** AI might suggest extra indexes even if the delay is in the connection pool or another service.

## After: clear prompt
```text
Context: The orders endpoint slows under load. You have the SQL, table/index definitions, read-only EXPLAIN plan (the database's proposed execution plan), sanitized trace and metric samples. No baseline times are supplied.
Task: Separate possible delays in the database, connection pool, service and downstream calls. Use the supplied evidence to prioritize safe checks, not guessed probabilities. Suggest query/index changes only if the plan supports them. Explain index write cost, which rows match (selectivity), rollout and rollback. No production EXPLAIN ANALYZE or schema changes without approval.
```

## Why it works better
Measure where the time is spent before changing code or tables [R14–R15].

## What you should check
Compare estimated and actual behavior on representative staging data. Measure latency and resource use; confirm the results have not changed and review rollback. Check existing indexes and use the application's real parameter binding.

> **Watch out:** EXPLAIN ANALYZE executes the statement. Even SELECT can be expensive or have side effects.

**Example note:** Synthetic input; the proposed checks have not been run.
