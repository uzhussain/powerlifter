---
title: Swap OpenAI SDK to Vercel AI Gateway
impact: HIGH
impactDescription: Preserve AI behavior while changing providers
tags: ai, openai, vercel, gateway
---

## Swap OpenAI SDK to Vercel AI Gateway

Keep prompt behavior and response shapes stable during the swap.

### Rules
- Centralize AI client creation in server-only code.
- Keep model names configurable via env.
- Preserve prompt templates and system messages.
- Add logging for latency, cost, and errors.

### Steps
1) Identify all AI entry points and prompts.
2) Replace OpenAI client usage with Vercel AI Gateway.
3) Preserve response schema and error handling.
4) Validate outputs on known prompt sets.

### Gotchas
- Minor model defaults can change output tone or length.
- Streaming behavior needs explicit handling in Next routes.
