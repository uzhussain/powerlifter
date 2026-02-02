---
title: Merge backend into existing Next.js repo
impact: CRITICAL
impactDescription: Establish monorepo boundaries and server-only code paths
tags: monorepo, architecture, boundaries, nextjs
---

## Merge backend into existing Next.js repo

Bring backend code into the frontend repo without leaking server-only modules into client bundles.

### Rules
- Create a clear server-only boundary (e.g., `src/server/` or `lib/server/`).
- No direct imports from server-only modules into client components.
- Co-locate shared types in a neutral location (e.g., `src/types/`).
- Keep API routes stable; do not change public paths yet.
- Prefer a single environment configuration source for server code.

### Suggested structure
```
src/
  app/
  server/
    api/
    jobs/
    db/
  types/
  lib/
```

### Gotchas
- Accidental client imports can leak secrets at build time.
- Mixing runtime code (edge vs node) without boundaries breaks deploys.
