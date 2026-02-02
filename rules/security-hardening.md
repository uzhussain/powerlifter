---
title: Security hardening for monorepo migration
impact: CRITICAL
impactDescription: Prevent auth and data leaks during consolidation
tags: security, auth, rate-limit, cors, csrf
---

## Security hardening for monorepo migration

Ensure that consolidating services does not lower security posture.

### Rules
- Enforce server-only access for secrets and credentials.
- Add rate limits on public routes and AI endpoints.
- Validate input on all endpoints (schema validation).
- Enforce CORS and CSRF where applicable.
- Maintain role checks and guard logic.

### Steps
1) Identify all public endpoints and protect them.
2) Add request validation to route handlers.
3) Configure rate limits per endpoint category.
4) Confirm auth/session handling matches legacy.
5) Review webhook verification and signatures.

### Gotchas
- Server Actions can be called from the client; treat them as public.
