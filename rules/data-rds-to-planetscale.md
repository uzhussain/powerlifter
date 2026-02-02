---
title: Migrate RDS to Planetscale Postgres
impact: CRITICAL
impactDescription: Data correctness and cutover safety
tags: data, postgres, rds, planetscale, migration
---

## Migrate RDS to Planetscale Postgres

Plan for schema parity, data transfer, and safe cutover with rollback options.

### Rules
- Establish schema parity before data transfer.
- Use a migration tool that supports Postgres to Postgres.
- Track read/write split periods for low-risk cutover.
- Validate critical queries and indexes after migration.
- Stage PG dumps in secure storage outside the repo.
- Map Planetscale Postgres env vars and keep them server-only.

### Steps
1) Export schema and data from RDS.
2) Apply schema to Planetscale Postgres.
3) Backfill data and verify row counts.
4) Validate key queries and constraints.
5) Switch read traffic, then write traffic.
6) Keep RDS as fallback until stable.

### Gotchas
- Extensions or custom functions may not exist in Planetscale.
- Long-running writes can fail without tuned timeouts and retries.
- Do not run production deploys or data mutation during analysis.
