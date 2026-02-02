---
title: Decide S3 strategy for Next.js monorepo
impact: MEDIUM
impactDescription: Maintain storage access and security
tags: storage, s3, uploads
---

## Decide S3 strategy for Next.js monorepo

Prefer keeping S3 unless a migration is explicitly required.

### Rules
- Keep bucket names and prefixes stable where possible.
- Use signed URLs for uploads and downloads.
- Store object metadata consistently.

### Steps
1) Inventory buckets, prefixes, and access patterns.
2) Decide keep vs migrate per bucket.
3) Update API routes to issue signed URLs.
4) Verify lifecycle rules and public access.

### Gotchas
- Public buckets often mask missing auth checks in apps.
- Large uploads may require multipart handling.
