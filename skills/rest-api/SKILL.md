---
name: rest-api
description: This skill should be loaded when designing REST API endpoints, writing API route handlers, consuming REST APIs, working with HTTP status codes, request/response shapes, authentication headers, pagination, versioning, or when the user asks about REST API design patterns and conventions.
version: 0.1.0
user-invocable: false
---

# REST API Conventions

Apply these conventions when designing or implementing REST APIs.

## Resource naming

- Use **nouns**, not verbs — the HTTP method is the verb.
- Use **plural** resource names: `/users`, `/posts`, `/comments`.
- Nest sub-resources when ownership is clear and nesting doesn't exceed 2 levels:
  ```
  GET  /projects/:id/members        ✓
  POST /projects/:id/members        ✓
  GET  /projects/:id/members/:uid/roles  ✗ (too deep — use /memberships/:id)
  ```
- Use kebab-case for multi-word resource names: `/project-members`.

## HTTP methods

| Method | Purpose | Idempotent | Body |
|--------|---------|-----------|------|
| `GET` | Read | Yes | No |
| `POST` | Create | No | Yes |
| `PUT` | Replace (full update) | Yes | Yes |
| `PATCH` | Partial update | No | Yes |
| `DELETE` | Delete | Yes | No |

- Use `PATCH` for partial updates — only include fields being changed in the body.
- Use `PUT` only when replacing an entire resource with a known, complete representation.

## Status codes

| Code | When to use |
|------|-------------|
| `200 OK` | Successful GET, PATCH, DELETE that returns data |
| `201 Created` | Successful POST that creates a resource |
| `204 No Content` | Successful DELETE or action with no response body |
| `400 Bad Request` | Malformed request, validation errors |
| `401 Unauthorized` | Missing or invalid authentication |
| `403 Forbidden` | Authenticated but not permitted |
| `404 Not Found` | Resource doesn't exist |
| `409 Conflict` | Conflict with current state (duplicate, version mismatch) |
| `422 Unprocessable Entity` | Semantically invalid (passes schema but fails business rules) |
| `429 Too Many Requests` | Rate limit exceeded |
| `500 Internal Server Error` | Unhandled server error |

## Request/response shapes

- Always respond with JSON (`Content-Type: application/json`).
- Use a consistent envelope for errors:
  ```json
  {
    "error": {
      "code": "VALIDATION_ERROR",
      "message": "Email is required",
      "fields": { "email": "required" }
    }
  }
  ```
- Return the created/updated resource in POST/PATCH responses — avoids a follow-up GET.
- Use `camelCase` for JSON keys when the client is JavaScript; `snake_case` when the client is Python/Ruby.

## Authentication

- Use `Authorization: Bearer <token>` for JWT/token-based auth.
- Never pass tokens in query parameters — they end up in logs.
- For API keys: `Authorization: Bearer <api-key>` or `X-API-Key: <api-key>` header.
- Validate tokens on every request — don't cache auth state in memory across requests.

## Pagination

- Use cursor-based pagination for large or frequently-updated datasets (stable page ordering).
- Use offset pagination for small datasets where jumping to a page number matters.
- Always return pagination metadata in the response:
  ```json
  {
    "data": [...],
    "pagination": {
      "cursor": "abc123",
      "has_more": true,
      "total": 847
    }
  }
  ```
- Default page size: 20–50. Maximum page size: 100. Never return unbounded results.

## Versioning

- Version APIs when breaking changes are necessary: `/v1/`, `/v2/`.
- Prefer URL versioning for public APIs (easy to see, cache-friendly).
- Additive changes (new fields, new endpoints) are non-breaking — don't require a version bump.

## Rate limiting

- Return `429 Too Many Requests` with a `Retry-After` header.
- Rate limit per user/API key, not per IP (IPs are shared in NAT/proxy environments).

## Idempotency

- Make POST endpoints idempotent for operations that shouldn't duplicate on retry: accept an `Idempotency-Key` header, store the result, return the stored result on duplicate requests.
- GET, PUT, and DELETE should always be naturally idempotent.
