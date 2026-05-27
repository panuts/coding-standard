# API Anti-Patterns

Common mistakes in REST API design.

---

## Verbs in URLs (RPC-Style URLs)

**Symptom:** Actions encoded in the URL path instead of using HTTP methods.

**Problem:** Inconsistent, unpredictable. Clients can't guess the URL. Breaks RESTful conventions and tooling.

```
# Bad
POST /createOrder
GET  /getOrderById?id=123
POST /cancelOrder/123
POST /updateOrderStatus
GET  /fetchAllActiveOrders

# Good
POST   /v1/orders
GET    /v1/orders/123
POST   /v1/orders/123/cancel
PATCH  /v1/orders/123
GET    /v1/orders?status=ACTIVE
```

**Fix:** Resources are nouns. HTTP methods (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`) express the action.

---

## Returning 200 OK for Errors

**Symptom:** Every response has status `200 OK`, with the real status buried in the body.

```json
// Bad — 200 OK with error payload
HTTP/1.1 200 OK
{
  "success": false,
  "errorCode": 404,
  "message": "Order not found"
}
```

**Problem:** Clients can't use standard HTTP error handling. Middleware (logging, alerting, circuit breakers) sees no errors. Breaks the HTTP contract.

**Fix:** Use the correct HTTP status codes. `404` for not found, `400` for bad input, `422` for business rule violations. See [[../Common/Standard-Http-Response|Standard HTTP Response]].

---

## Ignoring HTTP Method Semantics

**Symptom:** Using `GET` for operations with side effects, or `POST` for idempotent operations.

```
GET /orders/123/cancel     # Bad — GET must be safe (no side effects)
POST /orders/123           # Ambiguous — create or update?
```

**Fix:** Respect HTTP semantics. `GET` must be safe and idempotent. `DELETE` must be idempotent. `POST` is for creation and non-idempotent actions.

---

## Chatty API

**Symptom:** Clients need to make many requests to assemble a single screen or operation.

```
GET /user/1        → user data
GET /user/1/orders → orders
GET /user/1/address → address
GET /products/5    → product details (for each order item)
```

**Problem:** High latency, excessive round trips, poor mobile experience.

**Fix:**
- Design for the client's use case, not the data model. Return what the client needs in one call.
- Use composite responses: `GET /users/1?include=orders,address`.
- Use GraphQL or a BFF (Backend for Frontend) for highly varied client needs.
- Use HTTP/2 for parallel requests where granular APIs are required.

---

## One Giant Endpoint

**Symptom:** One endpoint that accepts wildly different payloads and does different things based on a `type` or `action` field.

```
POST /api/action
{ "type": "CREATE_ORDER", "data": { ... } }
{ "type": "CANCEL_ORDER", "data": { ... } }
{ "type": "SEND_EMAIL",   "data": { ... } }
```

**Problem:** Impossible to version independently. No HTTP method semantics. Mixed concerns, impossible to document.

**Fix:** Separate endpoints per resource and action.

---

## Inconsistent Response Shapes

**Symptom:** Different endpoints return data in different shapes. Some wrap in `data`, some don't. Error formats vary across endpoints.

```json
// Endpoint A
{ "order": { "id": "1" } }

// Endpoint B
{ "data": { "id": "1" } }

// Endpoint C (error)
{ "message": "not found" }

// Endpoint D (error)
{ "error": { "code": 404, "description": "not found" } }
```

**Problem:** Clients need special-case handling per endpoint. Impossible to write generic middleware.

**Fix:** Define one response envelope and one error format for the entire API. Enforce it in a central response builder. See [[../Common/Standard-Http-Response|Standard HTTP Response]].

---

## Versioning in the Wrong Place

**Symptom:** Version in query parameter, header only, or not versioned at all.

```
GET /orders?version=2       # Bad — query param versioning
GET /orders                 # Bad — no versioning
```

**Problem:** Query param versioning is easy to miss. No versioning means you can never make breaking changes. Header versioning is invisible in browser URLs and hard to test.

**Fix:** Version in the URL path — explicit, visible, cacheable, easy to route.

```
GET /v1/orders
GET /v2/orders
```

---

## Breaking Changes in Minor Versions

**Symptom:** Removing fields, renaming fields, or changing field types without bumping the major version.

**Problem:** Silently breaks clients that depend on the old shape.

**Fix:** Within a major version, only additive changes are allowed:
- Adding new optional fields ✓
- Adding new endpoints ✓
- Removing fields ✗ (breaking)
- Renaming fields ✗ (breaking)
- Changing field types ✗ (breaking)
- Changing response status codes ✗ (breaking)

---

## Leaking Internal Details in Errors

**Symptom:** Stack traces, SQL errors, internal file paths, or framework error messages returned to clients.

```json
// Bad
{
  "error": "org.springframework.dao.DataIntegrityViolationException: ...",
  "trace": "at com.example.OrderRepository.save(OrderRepository.java:45)\n..."
}
```

**Problem:** Exposes internal implementation. Helps attackers understand the system. OWASP A05.

**Fix:** Log the detail server-side. Return only a generic message and an error code to the client.

```json
{
  "error": {
    "code": "INTERNAL_ERROR",
    "message": "An unexpected error occurred.",
    "requestId": "550e8400-..."
  }
}
```

---

## No Pagination

**Symptom:** `GET /orders` returns all orders in the database in one response.

**Problem:** Response grows unbounded. Kills performance. Breaks clients with large datasets.

**Fix:** Paginate all list endpoints. Default page size 20, max 100. Cursor-based for large or real-time datasets. See [[../Common/API-Design|API Design — Pagination]].

---

## Ignoring Idempotency

**Symptom:** `POST /payments` has no idempotency mechanism. Network retries cause duplicate charges.

**Problem:** Unsafe retries. Double charges, double orders, duplicate emails.

**Fix:** Support `Idempotency-Key` header on non-idempotent operations. Store results keyed by idempotency key for 24+ hours. Return the same result for duplicate requests.

---

## Overloading GET with Side Effects

**Symptom:** A `GET` endpoint modifies state (updates a "last seen" timestamp, logs a view, consumes a token).

**Problem:** Browsers, proxies, and clients cache and replay `GET` requests. Side effects may execute multiple times unexpectedly. Violates HTTP `GET` semantics (safe + idempotent).

**Fix:** Any operation with side effects must use `POST`, `PUT`, `PATCH`, or `DELETE`. If you need to track a "view", do it asynchronously in the background — don't make it the client's concern.

---

## Using Query Parameters for Sensitive Data

**Symptom:** Tokens, passwords, or PII passed in the URL query string.

```
GET /reset-password?token=secret123&email=user@example.com
```

**Problem:** URLs are logged in access logs, browser history, Referrer headers, and proxy logs. Sensitive data is exposed.

**Fix:** Pass sensitive data in the request body (POST) or in headers (`Authorization`). Never in query parameters.

---

## Missing or Wrong Content-Type

**Symptom:** Returning JSON without `Content-Type: application/json`, or accepting any content type without validation.

**Problem:** Clients may misparse the response. MIME sniffing vulnerabilities. Clients sending XML to a JSON API get cryptic errors.

**Fix:** Always set `Content-Type: application/json; charset=utf-8`. Validate `Content-Type` on requests. Return `415 Unsupported Media Type` for unexpected media types.

---

## Related
- [[Code-Anti-Patterns|Code Anti-Patterns]]
- [[Architecture-Anti-Patterns|Architecture Anti-Patterns]]
- [[../Common/API-Design|API Design (REST)]]
- [[../Common/Standard-Http-Response|Standard HTTP Response]]
- [[../Security/OWASP-Top-10|OWASP Top 10]]
