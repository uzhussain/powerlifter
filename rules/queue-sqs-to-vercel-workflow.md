---
title: Replace SQS jobs with Vercel Workflow Devkit
impact: HIGH
impactDescription: Preserve async workflows and reliability
tags: queue, sqs, workflow, vercel
---

## Replace SQS jobs with Vercel Workflow Devkit

Map existing SQS jobs to Vercel Workflow Devkit flows with idempotency and retries.

### Rules
- Maintain job names and payload schemas for compatibility.
- Make all jobs idempotent and retry-safe.
- Record retry limits and backoff behavior.
- Cap concurrency and batch sizes for high-volume queues.
- Match SQS visibility timeouts with workflow retry windows.

### Steps
1) Inventory producers/consumers per queue.
2) Create a workflow per job type.
3) Map SQS retry behavior to workflow retries.
4) Add de-duplication keys where needed.
5) Define throttling for bottleneck queues.

### Gotchas
- Hidden background triggers can create duplicate jobs.
- Queue delays and visibility timeouts need explicit workflow handling.
- High-volume queues can overload DB writes without throttling.
