# Logging

---

## Guiding Principles

1. **Structured** — always emit JSON; never free-form text in production.
2. **Consistent** — same field names across all services.
3. **Actionable** — every log should answer: what happened, who triggered it, where, when, and why.
4. **Safe** — never log secrets, passwords, tokens, or PII.

---

## Log Levels

| Level | When to Use |
|-------|-------------|
| `ERROR` | Unexpected failure requiring human attention; operation could not complete |
| `WARN` | Degraded state; recoverable issue; deprecated usage; unexpected-but-handled situation |
| `INFO` | Normal lifecycle events: service start/stop, request received/completed, background job ran |
| `DEBUG` | Diagnostic detail for developers; disabled in production |
| `TRACE` | Very verbose; SQL queries, serialized payloads — never in production |

**Production default level: `INFO`**

---

## Standard JSON Log Format

Every log line must be a single JSON object on one line.

```json
{
  "timestamp": "2024-11-15T08:12:31.456Z",
  "level": "INFO",
  "service": "order-service",
  "version": "1.4.2",
  "environment": "production",
  "traceId": "463ac35c9f6413ad48485a3953bb6124",
  "spanId":  "b7ad6b7169203331",
  "requestId": "550e8400-e29b-41d4-a716-446655440000",
  "userId": "usr_abc123",
  "message": "Order placed successfully",
  "orderId": "ord_xyz789",
  "durationMs": 42
}
```

### Required Fields (every log line)

| Field | Type | Description |
|-------|------|-------------|
| `timestamp` | ISO 8601 UTC | When the event occurred |
| `level` | string | Log level in uppercase |
| `service` | string | Service name |
| `message` | string | Human-readable summary |

### Required Fields (request-scoped logs)

| Field | Type | Description |
|-------|------|-------------|
| `traceId` | string | Distributed trace ID (W3C or B3) |
| `requestId` | string | Per-request UUID |
| `spanId` | string | Current span ID |

### Recommended Fields

| Field | Description |
|-------|-------------|
| `version` | Service version / Git SHA |
| `environment` | `development`, `staging`, `production` |
| `userId` | Authenticated user ID (not PII like email) |
| `durationMs` | Operation duration in milliseconds |
| `errorCode` | Application-level error code |
| `stackTrace` | Included only on `ERROR` level |

---

## What to Log

### Always Log

- Service startup and shutdown (with config summary, without secrets)
- Incoming request start + completion: method, path, status code, duration
- Authentication events: login success/failure, token refresh, logout
- Authorization failures
- Background job start, completion, and failure
- External service calls: target, duration, status
- Circuit breaker state changes
- Database migration execution

### Log with DEBUG

- Query parameters and request body (redacted)
- Outgoing HTTP requests (URL, method, response status)
- Cache hits and misses
- Retry attempts

### Never Log

- Passwords, PINs, secrets, API keys, tokens
- Full credit card numbers (log only last 4 digits)
- SSN, national ID numbers
- Full email addresses (consider masking: `p***@example.com`)
- Session tokens, JWTs
- Private keys or certificates

---

## Correlation IDs

Propagate trace context across all service boundaries.

```
Incoming request → extract/generate traceId + requestId
                 → store in request context / MDC
                 → attach to all log lines
                 → forward in outgoing HTTP headers (traceparent / X-Request-ID)
```

Use **W3C Trace Context** (`traceparent` header) as the standard:

```
traceparent: 00-0af7651916cd43dd8448eb211c80319c-b7ad6b7169203331-01
```

---

## Request Logging

Log at the boundary (middleware/interceptor), not inside business logic.

### Log on Entry (DEBUG)
- HTTP method, URL path, client IP (anonymized), User-Agent

### Log on Exit (INFO)
- HTTP method, URL path, status code, duration in ms, requestId

```json
{
  "message": "HTTP request completed",
  "method": "POST",
  "path": "/v1/orders",
  "statusCode": 201,
  "durationMs": 87,
  "requestId": "550e8400-e29b-41d4-a716-446655440000"
}
```

---

## Error Logging

```json
{
  "level": "ERROR",
  "message": "Failed to save order to database",
  "errorCode": "DB_WRITE_FAILURE",
  "orderId": "ord_xyz789",
  "stackTrace": "...",
  "requestId": "550e8400-e29b-41d4-a716-446655440000"
}
```

- Log the error at the point it is **handled**, not where it is created or re-thrown.
- Include enough context to reproduce the issue: what was the input, what operation failed.

---

## Log Aggregation

- Ship logs to a centralized system: **ELK Stack**, **Grafana Loki**, **Datadog**, or **CloudWatch Logs**.
- Never rely on file-based logs alone in containerised environments.
- Retention: 30 days hot, 1 year cold (adjust per compliance requirements).
- Set up alerts on `ERROR` rate spikes and on specific error codes.

---

## Related
- [[Tracing|Tracing]] — how `traceId` and `spanId` are generated
- [[Alerting|Alerting]] — turning log patterns into alerts
- [[../../Java/Logging|Java Logging]] — SLF4J, Logback, MDC setup
- [[../../Security/Secure-API|Secure API — Audit Logging]]
