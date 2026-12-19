---
name: wordpress-debug
description: Diagnose and fix WordPress bugs, PHP errors, JavaScript issues, REST API failures, plugin conflicts, database problems and Docker development issues. Use when investigating unexpected behavior.
---

# WordPress Debugging

## Objective

Identify the root cause before changing code.

## Diagnostic workflow

1. Reproduce or understand the reported issue.
2. Identify the affected component.
3. Inspect the relevant execution path.
4. Check related hooks and dependencies.
5. Inspect available logs.
6. Identify the smallest reproducible cause.
7. Propose the smallest safe correction.

Do not make speculative changes.

## PHP debugging

Inspect:
- PHP errors and exceptions.
- Type errors.
- Undefined variables.
- Hook execution order.
- Incorrect return values.
- Missing dependencies.
- Unexpected database results.

## WordPress debugging

Check:
- Plugin activation.
- Theme compatibility.
- Hook registration.
- REST API permissions.
- Nonces.
- User capabilities.
- Object cache.
- Transients.
- Cron events.

## JavaScript debugging

Check:
- Browser console errors when available.
- React rendering.
- Invalid component props.
- Async request failures.
- Incorrect state updates.
- Gutenberg data stores.

## Docker debugging

All commands must run inside Docker.

Never install dependencies on the host.

Do not modify Docker configuration unless the issue requires it.

Do not run Composer, npm or build commands.

## Fix strategy

- Fix the root cause.
- Avoid unrelated refactoring.
- Preserve existing behavior.
- Avoid suppressing errors without understanding them.
- Do not modify lint configuration to hide problems.

## Final report

Summarize:
- Root cause.
- Files modified.
- Correction applied.
- Remaining risks.
- Tests or checks actually performed.
