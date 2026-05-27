# Standard HTTP Response

---

## Response Envelope

Use a consistent response envelope across all endpoints.

### Success Response

```json
{
  "data": { ... },
  "meta": {
    "requestId": "550e8400-e29b-41d4-a716-446655440000",
    "timestamp": "2024-11-15T08:12:31Z"
  }
}
```

### Success Response (Paginated List)

```json
{
  "data": [ ... ],
  "pagination": {
    "page": 1,
    "pageSize": 20,
    "totalItems": 243,
    "totalPages": 13,
    "hasNext": true,
    "hasPrev": false
  },
  "meta": {
    "requestId": "550e8400-e29b-41d4-a716-446655440000",
    "timestamp": "2024-11-15T08:12:31Z"
  }
}
```

### Error Response

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The request contains invalid parameters.",
    "details": [
      {
        "field": "email",
        "message": "Must be a valid email address."
      },
      {
        "field": "age",
        "message": "Must be a positive integer."
      }
    ]
  },
  "meta": {
    "requestId": "550e8400-e29b-41d4-a716-446655440000",
    "timestamp": "2024-11-15T08:12:31Z"
  }
}
```

---

## HTTP Status Code Reference

### 2xx — Success

| Code | Name | When to Use |
|------|------|-------------|
| `200 OK` | OK | Successful GET, PUT, PATCH, or DELETE |
| `201 Created` | Created | Successful POST that created a resource; include `Location` header |
| `202 Accepted` | Accepted | Request accepted for async processing; provide a polling URL |
| `204 No Content` | No Content | Successful DELETE or action with no response body |

### 3xx — Redirection

| Code | Name | When to Use |
|------|------|-------------|
| `301 Moved Permanently` | Moved Permanently | Resource permanently relocated; use for URL migrations |
| `302 Found` | Found | Temporary redirect (avoid — use 307) |
| `304 Not Modified` | Not Modified | Conditional GET — client cache is still valid |
| `307 Temporary Redirect` | Temporary Redirect | Temporary redirect preserving HTTP method |
| `308 Permanent Redirect` | Permanent Redirect | Permanent redirect preserving HTTP method |

### 4xx — Client Errors

| Code | Name | When to Use |
|------|------|-------------|
| `400 Bad Request` | Bad Request | Malformed syntax, invalid parameters, failed validation |
| `401 Unauthorized` | Unauthorized | Missing or invalid authentication credentials |
| `403 Forbidden` | Forbidden | Authenticated but not authorized for this action |
| `404 Not Found` | Not Found | Resource does not exist (or hidden for security) |
| `405 Method Not Allowed` | Method Not Allowed | HTTP method not supported; include `Allow` header |
| `409 Conflict` | Conflict | State conflict (duplicate creation, optimistic locking) |
| `410 Gone` | Gone | Resource permanently deleted and won't return |
| `415 Unsupported Media Type` | Unsupported Media Type | Content-Type not supported |
| `422 Unprocessable Entity` | Unprocessable Entity | Semantically invalid request (business rule violation) |
| `429 Too Many Requests` | Too Many Requests | Rate limit exceeded; include `Retry-After` header |

### 5xx — Server Errors

| Code | Name | When to Use |
|------|------|-------------|
| `500 Internal Server Error` | Internal Server Error | Unexpected server-side error (generic fallback) |
| `501 Not Implemented` | Not Implemented | Feature not yet implemented |
| `502 Bad Gateway` | Bad Gateway | Upstream service returned invalid response |
| `503 Service Unavailable` | Service Unavailable | Server temporarily unavailable; include `Retry-After` |
| `504 Gateway Timeout` | Gateway Timeout | Upstream service timed out |

---

## Standard Error Codes (Application-Level)

Define application error codes as machine-readable strings (SCREAMING_SNAKE_CASE):

| Code | HTTP Status | Description |
|------|------------|-------------|
| `VALIDATION_ERROR` | 400 | Request failed schema/field validation |
| `INVALID_PARAMETER` | 400 | A specific parameter value is unacceptable |
| `UNAUTHENTICATED` | 401 | No valid credentials provided |
| `TOKEN_EXPIRED` | 401 | Access token has expired |
| `FORBIDDEN` | 403 | Caller lacks permission for this action |
| `NOT_FOUND` | 404 | Requested resource does not exist |
| `CONFLICT` | 409 | Resource already exists or state conflict |
| `GONE` | 410 | Resource permanently removed |
| `RATE_LIMITED` | 429 | Request throttled; retry after the given delay |
| `INTERNAL_ERROR` | 500 | Unexpected internal failure |
| `SERVICE_UNAVAILABLE` | 503 | Downstream dependency unavailable |

---

## Async / Long-Running Operations

For operations that take > 1–2 seconds, use the async pattern:

**Step 1 — Accept the request:**
```http
POST /v1/reports/generate
→ 202 Accepted
Location: /v1/operations/op_abc123
```

**Step 2 — Poll for status:**
```json
GET /v1/operations/op_abc123
→ 200 OK
{
  "data": {
    "operationId": "op_abc123",
    "status": "RUNNING",
    "progress": 45,
    "createdAt": "2024-11-15T08:12:31Z"
  }
}
```

**Step 3 — Completed:**
```json
{
  "data": {
    "operationId": "op_abc123",
    "status": "SUCCEEDED",
    "result": { ... },
    "completedAt": "2024-11-15T08:12:55Z"
  }
}
```

Status values: `PENDING`, `RUNNING`, `SUCCEEDED`, `FAILED`, `CANCELLED`

---

## Versioning in Responses

Include the API version in responses so clients can detect version mismatches:

```json
{
  "meta": {
    "apiVersion": "v1",
    "requestId": "550e8400-e29b-41d4-a716-446655440000",
    "timestamp": "2024-11-15T08:12:31Z"
  }
}
```

---

## Rules of Thumb

- Always return `Content-Type: application/json; charset=utf-8` for JSON responses.
- Never return `200 OK` with an error payload — use the appropriate 4xx/5xx code.
- Never return an empty body for `200 OK`; use `204 No Content` instead.
- Do not leak internal details (stack traces, SQL errors) in error responses.
- Include `Location` header on `201 Created` pointing to the new resource.
- Include `Retry-After` header on `429` and `503`.

---

## Related
- [[Standard-Http-Headers|Standard HTTP Headers]]
- [[../Security/Secure-API|Secure API Design]]
