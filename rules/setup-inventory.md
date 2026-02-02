---
title: Inventory AWS services, routes, data, and auth
impact: CRITICAL
impactDescription: Establish a complete service map before moving anything
tags: discovery, inventory, aws, routing, auth, data
---

## Inventory AWS services, routes, data, and auth

Create a single source of truth for the current system. Do not migrate until this is complete.

### Checklist
- Audit `serverless.yml` and env-specific files (`serverless.dev.yml`, `serverless.prod.yml`) for:
  - Function list, handlers, runtimes, memory, timeouts, layers, and package sizes.
- List all Lambda functions with triggers, routes, and event sources.
- Capture Lambda runtime (node version), memory, and timeout settings.
- Map API Gateway routes: method, path, auth, request/response schema.
- Capture auth mechanisms (JWT, session, API keys) and role gates.
- Identify RDS schemas, tables, constraints, and critical queries.
- Enumerate SQS queues and their producers/consumers.
- List S3 buckets, key prefixes, lifecycle rules, and public access.
- Capture CloudFront behaviors and cache rules.
- Note Secrets Manager entries and rotation schedules.
- Record OpenAI usage points, prompt templates, and rate limits.
- Capture CloudWatch alerts, dashboards, log groups, and key metrics
  (invocations, duration, errors, throttles, cold starts).

### Outputs
- Service map with dependencies and data flows.
- Endpoint inventory with parity requirements.
- Top endpoints and hottest Lambdas ranked by usage and latency.
- Job/queue inventory with idempotency notes.
- Data migration plan inputs (schema + volume + downtime).

### Checkpoint
- Confirm with the user which high-usage endpoints must be prioritized
  before migration work starts.

### Safety
- Discovery is read-only. Do not run `serverless deploy` or any commands
  that modify AWS environments.

### Gotchas
- Hidden API routes in SDKs or background jobs can be missed.
- Queue consumers often embed DB writes that require migrations first.
