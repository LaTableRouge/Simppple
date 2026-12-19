---
name: wordpress-performance
description: Analyze and optimize WordPress performance, PHP execution, SQL queries, WP_Query, caching, HTTP requests, Gutenberg assets and frontend loading. Use when investigating slow pages or expensive operations.
---

# WordPress Performance

## Objective

Improve measurable performance without compromising functionality.

## Before optimizing

Identify:
- The affected execution path.
- The expensive operation.
- Its frequency.
- Its data volume.
- Existing caching mechanisms.
- Existing performance constraints.

Do not optimize based on assumptions alone.

## Database

Inspect:
- Repeated queries.
- N+1 query patterns.
- Expensive joins.
- Missing pagination.
- Unnecessary metadata queries.
- Inefficient WP_Query usage.

Prefer:
- WordPress database APIs.
- Appropriate indexes when justified.
- Query reuse.
- Pagination.
- Selective field retrieval.
- Prepared SQL queries.

Never modify database schema without approval.

## PHP

- Avoid repeated computations.
- Avoid expensive operations inside loops.
- Reduce unnecessary object creation.
- Avoid unnecessary remote requests.
- Cache expensive computations when appropriate.

## Caching

Evaluate:
- Object cache.
- Transients.
- Persistent caching.
- HTTP response caching.
- Application-level caching.

Always consider invalidation and data freshness.

Never cache user-specific or permission-sensitive data globally.

## HTTP and external APIs

- Reuse configured Guzzle clients.
- Set explicit timeouts.
- Avoid sequential requests when independent operations can safely run concurrently.
- Cache external responses only when appropriate.
- Respect rate limits.

## Frontend

- Avoid unnecessary JavaScript.
- Load assets only where needed.
- Reduce unnecessary React rendering.
- Avoid layout shifts.
- Respect responsive behavior.

## Validation

Compare before and after whenever measurements are available.

Do not claim performance improvements without evidence.

Prefer small measurable optimizations over large speculative refactors.
