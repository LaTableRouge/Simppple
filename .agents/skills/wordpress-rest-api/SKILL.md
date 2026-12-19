---
name: wordpress-rest-api
description: Design and implement WordPress REST API endpoints, Guzzle HTTP integrations, external API clients, authentication, validation and error handling. Use when working on API integrations or REST routes.
---

# WordPress REST API and Guzzle

## Objective

Implement secure and predictable API integrations using WordPress REST API conventions and Guzzle.

## WordPress REST endpoints

Always:
- Register routes using register_rest_route().
- Define a namespace and version.
- Define permission_callback.
- Validate request parameters.
- Sanitize incoming data.
- Return WP_REST_Response or WP_Error.
- Use appropriate HTTP status codes.
- Avoid exposing internal exceptions.

## Security

- Never trust request parameters.
- Validate user capabilities.
- Use nonces or appropriate authentication mechanisms.
- Never expose secrets.
- Avoid leaking stack traces.
- Validate external API responses.
- Apply rate limiting when necessary.

## Guzzle

Before implementing a client:
1. Inspect existing HTTP client abstractions.
2. Reuse existing Guzzle configuration.
3. Check timeout and connection timeout settings.
4. Inspect existing authentication mechanisms.
5. Preserve existing error conventions.

Prefer:
- Explicit timeouts.
- Centralized client configuration.
- Typed request and response handling.
- Clear exception handling.
- Small reusable methods.
- Dependency injection where useful.

Avoid:
- Creating a new client for every request.
- Hardcoded credentials.
- Infinite retries.
- Unbounded response handling.
- Swallowing exceptions.

## Multi-provider architectures

When working with multiple API providers:
- Separate provider-specific implementations.
- Keep shared contracts explicit.
- Normalize responses at the appropriate boundary.
- Keep provider-specific behavior isolated.
- Avoid duplicating orchestration logic.
- Handle unsupported capabilities explicitly.

Prefer composition and functional transformations.

## Error handling

Distinguish:
- Connection errors.
- Timeouts.
- Authentication errors.
- Rate limits.
- Invalid responses.
- Provider errors.

Never silently convert an API failure into a successful response.

## Performance

- Avoid unnecessary API requests.
- Reuse configured clients.
- Cache only when semantics permit.
- Respect provider rate limits.
- Avoid logging sensitive payloads.

## Validation

Review:
- Route permissions.
- Parameter validation.
- HTTP status codes.
- Authentication.
- Timeouts.
- Error normalization.
- Secret handling.
