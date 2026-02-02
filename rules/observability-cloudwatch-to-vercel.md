---
title: Replace CloudWatch observability with Vercel logging
impact: MEDIUM
impactDescription: Preserve visibility and alerting
tags: observability, logging, alerts
---

## Replace CloudWatch observability with Vercel logging

Preserve error visibility and event tracking after the move.

### Rules
- Keep error logging at parity with existing alerts.
- Preserve critical business metrics and traces.
- Use external sinks if required for compliance.

### Steps
1) Inventory CloudWatch log groups and alarms.
2) Map alerts to Vercel or external monitoring.
3) Update logging libraries for Next runtime.
4) Verify dashboards still reflect key events.

### Read-only metrics collection
- Capture Lambda invocations, duration, errors, throttles, and cold starts.
- Rank endpoints and functions by usage and failure rates.

### Gotchas
- Missing context fields can break downstream dashboards.
