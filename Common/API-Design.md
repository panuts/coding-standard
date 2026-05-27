# API Design (REST)

---

## Guiding Principles

1. **Resource-oriented** — URLs identify resources (nouns), not actions (verbs).
2. **Stateless** — every request carries all context needed; server holds no session state.
3. **Uniform interface** — consistent naming, response shape, and error format across all endpoints.
4. **HATEOAS (optional)** — include hypermedia links for discoverability in mature APIs.

---

## URL Design

### Use Nouns, Not Verbs

```
# Good
GET  /v1/orders
POST /v1/orders
GET  /v1/orders/{id}

# Bad
GET  /v1/getOrders
POST /v1/createOrder
GET  /v1/order/fetch/{id}
```

### Plural Resource Names

```
/v1/orders          not /v1/order
/v1/users           not /v1/user
/v1/products        not /v1/product
```

### Nested Resources — Max 2 Levels Deep

```
/v1/orders/{orderId}/items            # OK
/v1/orders/{orderId}/items/{itemId}   # OK
/v1/orders/{orderId}/items/{itemId}/details/{detailId}  # Too deep — flatten it
```

### Actions on Resources — Use Sub-Resources or Query Params

```
POST /v1/orders/{id}/cancel       # action as sub-resource
POST /v1/orders/{id}/confirm
GET  /v1/orders?status=cancelled  # filter via query param
```

### Lowercase, Hyphen-Separated

```
/v1/order-items       not /v1/orderItems  or /v1/order_items
/v1/payment-methods   not /v1/paymentMethods
```

---

## HTTP Method Usage

| Method | Usage | Body | Idempotent | Safe |
|--------|-------|------|-----------|------|
| `GET` | Read resource(s) | No | Yes | Yes |
| `POST` | Create resource or trigger action | Yes | No | No |
| `PUT` | Full replacement of resource | Yes | Yes | No |
| `PATCH` | Partial update | Yes | No | No |
| `DELETE` | Remove resource | No | Yes | No |

- Use `PUT` only for full replacement; use `PATCH` for partial updates.
- `DELETE` should be idempotent — deleting a non-existent resource returns `404`, not `500`.

---

## Versioning

### URL Path Versioning (Recommended)

```
/v1/orders
/v2/orders
```

- Simple, visible, easy to route at the gateway.
- Increment major version only on breaking changes.

### Header Versioning (Alternative)

```
Accept: application/vnd.example.v2+json
```

- Cleaner URLs but harder to test in a browser.

### Rules
- Never break a published version — add a new version instead.
- Support N-1 versions; announce deprecation with `Deprecation` + `Sunset` headers.
- Document the migration path when releasing a new major version.

---

## Pagination

### Cursor-Based (Preferred for large / real-time datasets)

```
GET /v1/orders?cursor=eyJpZCI6MTIzfQ&limit=20

Response:
{
  "data": [...],
  "pagination": {
    "nextCursor": "eyJpZCI6MTQzfQ",
    "prevCursor": "eyJpZCI6MTAzfQ",
    "hasNext": true,
    "hasPrev": true,
    "limit": 20
  }
}
```

### Offset-Based (Simpler, acceptable for small datasets)

```
GET /v1/orders?page=3&pageSize=20

Response:
{
  "data": [...],
  "pagination": {
    "page": 3,
    "pageSize": 20,
    "totalItems": 243,
    "totalPages": 13,
    "hasNext": true,
    "hasPrev": true
  }
}
```

### Rules
- Default `pageSize` / `limit`: 20. Maximum: 100.
- Always include `hasNext` / `hasPrev`.
- Return total count only for offset pagination (cursor-based total count is expensive).

---

## Filtering, Sorting, Searching

### Filtering

```
GET /v1/orders?status=PENDING
GET /v1/orders?status=PENDING,CONFIRMED   # multi-value (comma-separated)
GET /v1/orders?createdAfter=2024-01-01&createdBefore=2024-12-31
GET /v1/users?age[gte]=18&age[lte]=65     # range operators
```

### Sorting

```
GET /v1/orders?sort=createdAt             # ascending default
GET /v1/orders?sort=-createdAt            # descending (leading minus)
GET /v1/orders?sort=-createdAt,customerName  # multi-field
```

### Field Selection (Sparse Fieldsets)

```
GET /v1/orders?fields=id,status,total     # return only requested fields
```

### Full-Text Search

```
GET /v1/products?q=running+shoes
```

---

## Request & Response Body

- Always use `application/json` with `charset=utf-8`.
- Use `camelCase` for JSON field names.
- Use ISO 8601 for dates: `"2024-11-15T08:12:31Z"`.
- Use strings for monetary values to avoid floating-point errors: `"total": "19.99"` or represent as integers in the smallest currency unit (cents).
- Null vs. absent: omit fields that are not applicable; use `null` only when explicitly unset.

---

## Idempotency

For non-idempotent operations (`POST`, `PATCH`), support an `Idempotency-Key` header:

```
POST /v1/payments
Idempotency-Key: 550e8400-e29b-41d4-a716-446655440000
```

- Server stores the response keyed by the idempotency key for 24–72 hours.
- Same key + same request → returns the original response without re-processing.
- Same key + different body → return `422 Unprocessable Entity`.

---

## Long-Running Operations

See [[Standard-Http-Response#Async / Long-Running Operations|Standard HTTP Response — Async Pattern]].

---

## Deprecation

```http
HTTP/1.1 200 OK
Deprecation: Sun, 01 Jun 2025 00:00:00 GMT
Sunset: Sun, 01 Jun 2026 00:00:00 GMT
Link: <https://api.example.com/v2/orders>; rel="successor-version"
```

---

## API Documentation

- All APIs must have an **OpenAPI 3.x** spec committed alongside the code.
- Spec location: `api/openapi/<service-name>.yaml`.
- Generate docs automatically in CI; never let spec drift from the implementation.

---

## Related
- [[Standard-Http-Headers|Standard HTTP Headers]]
- [[Standard-Http-Response|Standard HTTP Response]]
- [[../Security/Secure-API|Secure API Design]]
