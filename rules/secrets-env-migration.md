---
title: Move Secrets Manager values to Vercel env
impact: CRITICAL
impactDescription: Prevent credential leaks during the migration
tags: secrets, env, security
---

## Move Secrets Manager values to Vercel env

Maintain secret scopes and rotation discipline while changing platforms.

### Rules
- Never expose secrets to client bundles.
- Keep env names consistent where possible.
- Separate preview and production secrets.
- Document rotation schedules.

### Steps
1) Export secret inventory with owners and usages.
2) Map each secret to Vercel env with scope.
3) Update server-only modules to read from env.
4) Remove Secrets Manager usage once stable.

### Gotchas
- Build-time env injection can leak secrets if imported in client code.
