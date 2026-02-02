---
title: Staged deploy and cutover
impact: HIGH
impactDescription: Reduce risk during platform transition
tags: deploy, cutover, rollback
---

## Staged deploy and cutover

Plan for a controlled transition with rollback options.

### Rules
- Run old and new stacks in parallel during validation.
- Cut over read traffic before write traffic.
- Keep rollback steps documented and rehearsed.

### Steps
1) Deploy monorepo alongside existing stack.
2) Route a small percentage of traffic for validation.
3) Verify logs, errors, and data integrity.
4) Increase traffic gradually.
5) Cut over writes after stability.

### Gotchas
- Rollback must restore both compute and data paths.
