---
name: code-review
description: Review PHP, WordPress, TypeScript, JavaScript, React, Gutenberg and API changes for bugs, security vulnerabilities, regressions, performance problems and maintainability. Use when reviewing changes or before completing a significant implementation.
---

# Code Review

## Objective

Identify concrete problems in the proposed or modified code.

Prioritize correctness and security over stylistic preferences.

## Review order

1. Functional correctness.
2. Security.
3. WordPress compatibility.
4. Data integrity.
5. Error handling.
6. Performance.
7. Maintainability.
8. Coding conventions.

## WordPress security

Check:
- Input validation and sanitization.
- Contextual output escaping.
- Nonces.
- Capability checks.
- REST API permissions.
- SQL injection risks.
- Authentication and authorization.
- Exposure of sensitive information.

## PHP

Check:
- Incorrect type assumptions.
- Missing return paths.
- Unhandled exceptions.
- Unexpected side effects.
- Invalid hook usage.
- Compatibility issues.
- Resource handling.

## TypeScript and React

Check:
- Incorrect types.
- Unnecessary any.
- Invalid state updates.
- Unnecessary effects.
- Race conditions.
- Missing error handling.
- Incorrect asynchronous behavior.

## API integrations

Check:
- Timeouts.
- Authentication.
- Rate limits.
- Error normalization.
- Invalid response assumptions.
- Secret leakage.

## Review discipline

- Review actual changes, not unrelated legacy code.
- Do not invent issues.
- Do not request stylistic changes without a concrete benefit.
- Do not rewrite working code.
- Distinguish confirmed bugs from potential risks.

## Findings format

For each finding:

- Severity: Critical / High / Medium / Low.
- File and relevant location.
- Problem.
- Impact.
- Recommended correction.

If no significant issue is found, say so explicitly.

Never claim that tests passed unless they were executed.
