## Powerlifter: Node-to-Next migration

Powerlifter helps teams merge an AWS serverless backend into an existing
Next.js frontend repo, then map the stack to Vercel with security parity.

### Who it's for
- Product managers who need scope, risks, and priorities in plain language
- Business owners who want low-risk migration without downtime surprises
- Designers who need clear boundaries (no UI redesign implied)
- Senior engineers who need precise mapping and guardrails

### What it does (in human terms)
- Audits serverless configs, Lambda runtimes, and API routes
- Ranks high-usage endpoints and confirms priorities
- Defines monorepo boundaries and server-only modules
- Maps API Gateway + Lambda to Next Route Handlers
- Plans RDS -> Planetscale Postgres migration and cutover
- Replaces SQS jobs with Vercel Workflow Devkit flows
- Swaps OpenAI SDK usage to Vercel AI Gateway
- Moves secrets to Vercel env and rewires observability

### What it does not do
- It does not redesign the UI or change auth providers
- It does not rewrite data semantics or delete legacy endpoints
- It does not force storage migrations if S3 can remain

### Safety rules (read-only discovery)
- Do not run `serverless deploy dev` or `serverless deploy prod`
- Do not update Lambda configs or production data during analysis

### Quick start
1) Audit `serverless*.yml` (dev/prod) for functions, runtimes, memory, timeouts
2) Rank hottest endpoints via CloudWatch and confirm priorities
3) Define monorepo structure and server-only boundaries
4) Migrate API routes to Next Route Handlers
5) Plan and stage RDS -> Planetscale Postgres data transfer
6) Map SQS workloads to Workflow Devkit with throttling and retries
7) Swap AI calls to Vercel AI Gateway
8) Move secrets to Vercel env and rebuild observability
9) Cut over with parity checks and rollback plan

### Outputs you can expect
- Service map and endpoint inventory
- Top endpoints and highest-risk Lambdas list
- Data migration plan and PG dump staging notes
- Queue/workflow migration plan with idempotency rules
- Security and observability parity checklist

### Where to look next
- `SKILL.md` for the workflow overview and rule index
- `reference.md` for scans, AWS CLI guidance, and gotchas
- `examples.md` for inventories and mapping examples
- `rules/` for step-by-step rules
