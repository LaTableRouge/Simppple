---
name: wordpress-plugin
description: Develop and maintain custom WordPress plugins using PHP 8.3, WordPress APIs, hooks, filters, secure architecture, services and dependency injection. Use when creating or modifying plugin functionality.
---

# WordPress Plugin Development

## Objective

Develop robust, secure and maintainable WordPress plugins while respecting the existing architecture.

## Before coding

1. Inspect the plugin structure.
2. Identify its bootstrap and initialization process.
3. Locate existing hooks, services and utilities.
4. Identify related classes and functions.
5. Reuse existing patterns.

Do not create a new architecture if an existing one already solves the problem.

## Architecture

- Prefer functional and composable code.
- Use classes only when they provide clear architectural value.
- Keep responsibilities separated.
- Avoid unnecessary service containers and abstractions.
- Use namespaces for custom PHP code.
- Keep WordPress integration separate from business logic when practical.

## WordPress APIs

Prefer native WordPress APIs for:
- Hooks and filters.
- Options and metadata.
- Transients and caching.
- HTTP requests.
- Database access.
- Users and capabilities.
- Cron and scheduled events.
- Plugin lifecycle.

Never reinvent an existing WordPress feature without justification.

## Security

- Sanitize incoming data.
- Validate all external input.
- Escape all rendered output.
- Check capabilities.
- Use nonces for privileged actions.
- Use prepared SQL queries.
- Never trust external API responses.
- Never expose API keys or secrets.

## PHP

- Use explicit types and return types.
- Follow WordPress Coding Standards.
- Avoid unnecessary global functions.
- Handle exceptions explicitly.
- Keep functions small.
- Avoid unnecessary dependencies.

## Performance

- Avoid repeated database queries.
- Avoid expensive operations inside frequently executed hooks.
- Cache expensive computations where appropriate.
- Avoid unnecessary remote HTTP calls.
- Use pagination for large datasets.

## Implementation

- Modify only relevant files.
- Preserve public APIs unless explicitly requested.
- Preserve existing hooks and filters.
- Avoid breaking backward compatibility.
- Do not introduce dependencies.

## Validation

Review:
- Security.
- WordPress compatibility.
- Error handling.
- Performance.
- Naming conventions.
- Existing architecture.

Never claim that tests passed unless they were actually executed.
