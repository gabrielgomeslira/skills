---
name: api-design
description: Design or review HTTP/REST APIs and OpenAPI specs - resources, naming, status codes, errors, pagination, versioning, idempotency and security. Use when the user asks to design endpoints, create or review an API contract, write an OpenAPI spec, or review an existing endpoint.
---

# API Design

## Process

1. Clarify consumers (web, mobile, partners, internal services) and main use cases.
2. Model **resources** (nouns) and their relationships before endpoints.
3. Define endpoints, request/response schemas and errors.
4. Write or update the OpenAPI 3.1 spec if the project uses one.
5. Review against the checklist below.

## Conventions

- **URLs**: plural nouns, kebab-case, nesting max one level: `/users/{id}/orders`. No verbs in paths; for real actions use a sub-resource: `POST /orders/{id}/cancel`.
- **Methods**: GET (read, safe), POST (create / action), PUT (full replace, idempotent), PATCH (partial update), DELETE (idempotent).
- **Status codes**: 200 OK, 201 Created (+ `Location`), 202 Accepted (async), 204 No Content, 400 invalid input, 401 not authenticated, 403 not allowed, 404 not found, 409 conflict, 422 validation failed, 429 rate limited, 5xx server errors only.
- **JSON**: consistent casing (pick camelCase or snake_case and keep it), ISO 8601 UTC timestamps, IDs as strings, money as integer minor units + currency.
- **Errors**: one format everywhere, ideally RFC 9457 Problem Details:
  ```json
  { "type": "https://example.com/errors/validation", "title": "Validation failed", "status": 422,
    "detail": "email is invalid", "errors": [{ "field": "email", "message": "must be a valid email" }] }
  ```
- **Pagination**: cursor-based for large or changing collections (`?limit=50&cursor=...` returning `next_cursor`); offset only for small, stable lists. Always cap `limit`.
- **Filtering / sorting**: `?status=active&sort=-created_at`.
- **Versioning**: pick one strategy (URL `/v1` or header) and document it. Additive changes do not need a new version; removing or renaming fields does.
- **Idempotency**: support an `Idempotency-Key` header on POSTs that create payments, orders or other side effects.
- **Concurrency**: use `ETag` / `If-Match` for updates where lost writes matter.

## Review checklist

- [ ] Every endpoint has an auth requirement defined
- [ ] Authorization checks resource ownership (no IDOR)
- [ ] Inputs validated with clear limits (lengths, ranges, enums)
- [ ] No internal details leaked in errors (stack traces, SQL)
- [ ] List endpoints are paginated and bounded
- [ ] Breaking changes identified and versioned
- [ ] Rate limits defined for public endpoints
- [ ] Response does not over-expose fields (passwords, internal flags)
- [ ] Examples for every request and response in the spec

## Output

For a design: a table of endpoints (method, path, purpose, auth, success code) plus schemas and the error format. For a review: findings grouped as Breaking / Should fix / Suggestions, each with the endpoint and a concrete change.
