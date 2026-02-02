---
title: Map Lambda + API Gateway to Next Route Handlers
impact: HIGH
impactDescription: Preserve API surface while moving to Next.js
tags: api, lambda, api-gateway, nextjs, routes
---

## Map Lambda + API Gateway to Next Route Handlers

Preserve method/path parity and response shapes when moving to Next.js App Router.

### Rules
- Keep paths and methods stable for existing clients.
- Prefer Route Handlers for existing REST endpoints.
- Use Server Actions only for internal form submissions.
- Document runtime needs (node vs edge) per route.
- Map Lambda runtime (node version), memory, and timeout to Next
  route expectations.
- Normalize error handling and status codes to match legacy.

### Migration steps
1) Create `app/api/.../route.ts` for each existing endpoint.
2) Move request validation and auth checks into server-only helpers.
3) Map API Gateway auth (JWT/API key) to Next middleware or route checks.
4) Keep headers, status codes, and response JSON shape identical.

### Gotchas
- Implicit API Gateway transforms must be replicated explicitly.
- Event-context logic in Lambda (headers, stage) needs adaptation.
- Migrate the heaviest endpoints first to avoid performance regressions.
