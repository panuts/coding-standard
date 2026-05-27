# Distributed Tracing

---

## Standard

Use **OpenTelemetry (OTel)** as the instrumentation standard — vendor-neutral, widely supported.

Export traces to: **Jaeger**, **Grafana Tempo**, **Zipkin**, **Datadog APM**, or **AWS X-Ray** via the OTel Collector.

---

## Core Concepts

| Term | Definition |
|------|-----------|
| **Trace** | The complete journey of a request across all services |
| **Span** | A single unit of work within a trace (one service call, one DB query) |
| **Trace ID** | Unique identifier shared by all spans in one trace |
| **Span ID** | Unique identifier for one span |
| **Parent Span ID** | Links a span to its parent, forming the trace tree |
| **Context Propagation** | Passing trace context across service boundaries via headers |

---

## W3C Trace Context (Standard Headers)

Always use **W3C Trace Context** headers for context propagation:

```
traceparent: 00-{traceId}-{spanId}-{flags}
tracestate:  vendor-specific key=value pairs (optional)
```

### `traceparent` breakdown

```
00  -  0af7651916cd43dd8448eb211c80319c  -  b7ad6b7169203331  -  01
 │             traceId (32 hex)              spanId (16 hex)    flags
 │                                                              01 = sampled
version
```

### Propagation Rules

- Every inbound service must **extract** the `traceparent` header (or create one if absent).
- Every outbound call must **inject** the current `traceparent` into the request headers.
- Never generate a new trace ID mid-request — always inherit from the parent.

---

## Span Naming Convention

```
# HTTP server spans — method + route template (not actual path)
GET /v1/orders
POST /v1/orders/{id}/cancel

# HTTP client spans — method + host
GET payment-service
POST notification-service

# Database spans — system + operation
postgresql SELECT
postgresql INSERT
redis GET

# Messaging spans — system + topic + direction
kafka order.placed send
kafka order.placed receive

# Internal spans — service + operation name
order-service placeOrder
order-service validateCart
```

**Use route templates, not actual values:**
```
# Good
GET /v1/orders/{id}

# Bad — high cardinality, pollutes trace data
GET /v1/orders/ord_abc123
```

---

## Mandatory Span Attributes

Set these attributes on every span where applicable.

### HTTP Server Spans

| Attribute | Example |
|-----------|---------|
| `http.method` | `GET` |
| `http.route` | `/v1/orders/{id}` |
| `http.url` | `https://api.example.com/v1/orders/123` |
| `http.status_code` | `200` |
| `http.request_content_length` | `1234` |
| `net.peer.ip` | `203.0.113.1` |

### HTTP Client Spans

| Attribute | Example |
|-----------|---------|
| `http.method` | `POST` |
| `http.url` | `https://payment-service/v1/charges` |
| `http.status_code` | `201` |
| `net.peer.name` | `payment-service` |

### Database Spans

| Attribute | Example |
|-----------|---------|
| `db.system` | `postgresql` |
| `db.name` | `orders` |
| `db.operation` | `SELECT` |
| `db.statement` | `SELECT * FROM orders WHERE id = $1` |
| `db.user` | `app_user` |

### Messaging Spans

| Attribute | Example |
|-----------|---------|
| `messaging.system` | `kafka` |
| `messaging.destination` | `order.placed` |
| `messaging.operation` | `send` / `receive` |
| `messaging.message_id` | `msg_abc123` |

### Custom Business Attributes

Add business-relevant attributes to make traces actionable:

```
order.id = "ord_xyz789"
customer.id = "cust_abc123"
order.total = "149.99"
payment.method = "card"
```

---

## Span Status and Events

### Set Span Status on Error

```java
// Java (OTel SDK)
span.setStatus(StatusCode.ERROR, "Payment declined");
span.recordException(exception);
```

```go
// Go (OTel SDK)
span.SetStatus(codes.Error, "Payment declined")
span.RecordError(err)
```

### Add Events for Significant Moments

```java
span.addEvent("order.validated");
span.addEvent("stock.reserved", Attributes.of(
    AttributeKey.stringKey("productId"), productId
));
```

---

## Sampling Strategy

| Environment | Strategy | Rate |
|-------------|----------|------|
| Development | Always-on (head-based) | 100% |
| Staging | Head-based | 100% |
| Production (low traffic) | Head-based | 100% |
| Production (high traffic) | Head-based | 10–20% |
| Errors (all environments) | Tail-based | 100% of errors |

**Tail-based sampling** (keep 100% of traces containing errors or slow spans) requires the OTel Collector or a compatible backend.

---

## OTel Collector Pipeline

```
Services (instrumented)
    ↓ OTLP (gRPC or HTTP)
OTel Collector
    ├── Processors: batch, tail-sampling, resource-detection
    └── Exporters → Jaeger / Tempo / Datadog / Zipkin
```

Use the **OTel Collector** as an intermediary — decouples services from the backend. Switch backends without redeploying services.

---

## Correlation: Traces ↔ Logs ↔ Metrics

The full power of observability comes from correlating all three pillars.

- **Log → Trace:** include `traceId` and `spanId` in every log line so you can jump from a log to the corresponding trace.
- **Trace → Logs:** backends like Grafana Tempo can look up logs by `traceId`.
- **Trace → Metrics:** use exemplars — Prometheus histograms can embed a `traceId` sample so you can jump from a slow p99 bucket directly to a trace.

```json
// Log entry linking to trace
{
  "message": "Order placed",
  "traceId": "463ac35c9f6413ad48485a3953bb6124",
  "spanId": "b7ad6b7169203331"
}
```

---

## Related
- [[Logging|Logging]] — embedding traceId in log lines
- [[Metrics|Metrics]] — trace exemplars in histograms
- [[../Standard-Http-Headers|Standard HTTP Headers — traceparent]]
