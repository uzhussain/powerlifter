---
title: Verify parity after migration
impact: HIGH
impactDescription: Validate behavior before full cutover
tags: testing, parity, verification
---

## Verify parity after migration

Run focused parity checks on routes, data, and jobs before full cutover.

### Rules
- Compare responses on critical endpoints.
- Validate auth/role behavior with known users.
- Verify async job execution and retries.
- Confirm data integrity with row counts and checksums.

### Steps
1) Build a critical-path test list.
2) Run smoke tests against old and new stacks.
3) Compare outputs and error rates.
4) Fix discrepancies before cutover.

### Gotchas
- Hidden feature flags can change behavior between stacks.
