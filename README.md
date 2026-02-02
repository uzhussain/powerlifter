## Powerlifter: Node-to-Next migration

Powerlifter consolidates an AWS serverless backend into an existing Next.js frontend repo and maps the stack to Vercel primitives with security parity.

### Who it's for
- Teams with a Next.js frontend and a separate Node backend repo
- Migrations off Lambda/API Gateway/RDS/SQS/CloudFront
- Groups that want a single monorepo with shared types and deploy surface

### What it does (in human terms)
- Inventories current AWS services, routes, data flows, and auth gates
- Defines monorepo boundaries and server-only modules
- Maps API Gateway + Lambda to Next.js Route Handlers
- Plans RDS -> Planetscale Postgres migration and cutover
- Replaces SQS jobs with Vercel Workflow Devkit flows
- Swaps OpenAI SDK usage to Vercel AI Gateway
- Moves secrets to Vercel env and rewires observability

### What it does not do
- It does not redesign UI or change auth providers
- It does not rewrite data semantics or delete legacy endpoints
- It does not force storage migrations if S3 can remain

### Quick start
1) Inventory AWS services, routes, jobs, data, and secrets
2) Define monorepo structure and server-only boundaries
3) Migrate API routes to Next.js Route Handlers
4) Plan and execute data migration to Planetscale Postgres
5) Map async jobs to Vercel Workflow Devkit
6) Swap AI calls to Vercel AI Gateway
7) Move secrets to Vercel env and rebuild observability
8) Cut over with parity checks and rollback plan

### Where to look next
- `SKILL.md` for the workflow overview and rule index
- `reference.md` for scans, mapping tips, and gotchas
- `examples.md` for inventory and mapping examples
- `rules/` for focused rules you can follow step by step
