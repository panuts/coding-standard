---
tags:
  - golang
  - logging
  - observability
  - anomaly-detection
  - coding-standard
created: 2026-05-22
related:
  - "[[Anomaly Detection - Log Field Mapping]]"
---

# Go — Structured Logging Standard

> [!abstract] Purpose
> Define a consistent JSON log structure for Go services so that logs can be parsed, aggregated, and fed into the [[Anomaly Detection - Log Field Mapping|anomaly detection pipeline]] without custom per-service transforms.

---

## Log Schema

Every log line is a **single JSON object** on stdout.

```json
{
  "ts":        "2026-05-22T10:30:00.123Z",
  "level":     "INFO",
  "service":   "order-api",
  "env":       "production",
  "trace_id":  "4bf92f3577b34da6",
  "span_id":   "00f067aa0ba902b7",

  "http": {
    "method":     "POST",
    "path":       "/api/v1/orders",
    "status":     200,
    "latency_ms": 143,
    "req_bytes":  512,
    "resp_bytes": 1024,
    "client_ip":  "203.0.113.42"
  },

  "error": {
    "type":    "db_timeout",
    "message": "connection pool exhausted"
  },

  "user_id":   "u_12345",
  "tenant_id": "t_abc",
  "operation": "create_order",

  "msg": "request handled"
}
```

### Required Fields

| Field | Type | Description |
|---|---|---|
| `ts` | string (RFC3339Nano) | UTC timestamp |
| `level` | string | `DEBUG` `INFO` `WARN` `ERROR` |
| `service` | string | Service name, kebab-case |
| `env` | string | `production` `staging` `development` |
| `trace_id` | string | Distributed trace ID (pass via header `X-Trace-ID`) |
| `msg` | string | Human-readable summary — **not** used for metrics |

### Optional Groups

| Group | When to include |
|---|---|
| `http.*` | Every HTTP request/response |
| `error.*` | Any `level=WARN` or `level=ERROR` |
| `user_id`, `tenant_id` | Authenticated endpoints |
| `operation` | Business actions (order, payment, login) |

---

## Implementation

### 1. Logger Setup (`logger/logger.go`)

Uses **`log/slog`** (stdlib, Go 1.21+). For high-throughput services, swap to [[#zerolog Alternative|zerolog]].

```go
package logger

import (
    "log/slog"
    "os"
    "time"
)

func New() *slog.Logger {
    return slog.New(slog.NewJSONHandler(os.Stdout, &slog.HandlerOptions{
        Level: slog.LevelDebug,
        ReplaceAttr: func(_ []string, a slog.Attr) slog.Attr {
            if a.Key == slog.TimeKey {
                a.Key = "ts"
                a.Value = slog.StringValue(a.Value.Time().UTC().Format(time.RFC3339Nano))
            }
            return a
        },
    }))
}
```

### 2. HTTP Middleware (`middleware/logging.go`)

Emit **one log per request** at the end — not at start — so latency is available.

```go
package middleware

import (
    "log/slog"
    "net/http"
    "time"

    "github.com/google/uuid"
)

func Logging(log *slog.Logger, next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        start := time.Now()

        traceID := r.Header.Get("X-Trace-ID")
        if traceID == "" {
            traceID = uuid.NewString()
        }

        rw := &responseWriter{ResponseWriter: w, status: 200}
        next.ServeHTTP(rw, r)

        latency := time.Since(start).Milliseconds()
        lvl := slog.LevelInfo
        if rw.status >= 500 {
            lvl = slog.LevelError
        } else if rw.status >= 400 {
            lvl = slog.LevelWarn
        }

        log.LogAttrs(r.Context(), lvl, "request handled",
            slog.String("trace_id", traceID),
            slog.String("service",  "order-api"),
            slog.String("env",      "production"),
            slog.Group("http",
                slog.String("method",    r.Method),
                slog.String("path",      r.URL.Path),
                slog.Int("status",       rw.status),
                slog.Int64("latency_ms", latency),
                slog.Int64("req_bytes",  r.ContentLength),
                slog.Int("resp_bytes",   rw.bytesWritten),
                slog.String("client_ip", r.RemoteAddr),
            ),
        )
    })
}

type responseWriter struct {
    http.ResponseWriter
    status       int
    bytesWritten int
}

func (rw *responseWriter) WriteHeader(code int) {
    rw.status = code
    rw.ResponseWriter.WriteHeader(code)
}

func (rw *responseWriter) Write(b []byte) (int, error) {
    n, err := rw.ResponseWriter.Write(b)
    rw.bytesWritten += n
    return n, err
}
```

### 3. Business Events

```go
// Successful order
log.LogAttrs(ctx, slog.LevelInfo, "order created",
    slog.String("trace_id",  traceID),
    slog.String("operation", "create_order"),
    slog.String("user_id",   userID),
    slog.String("order_id",  order.ID),
    slog.Float64("amount",   order.Total),
    slog.String("currency",  "THB"),
    slog.Int("items_count",  len(order.Items)),
)

// Payment failure
log.LogAttrs(ctx, slog.LevelWarn, "payment failed",
    slog.String("trace_id",  traceID),
    slog.String("operation", "payment"),
    slog.String("user_id",   userID),
    slog.Group("error",
        slog.String("type",    "card_declined"),
        slog.String("message", err.Error()),
    ),
)
```

### 4. External / Partner API Calls

```go
func callPartnerAPI(ctx context.Context, log *slog.Logger, endpoint string) {
    start := time.Now()
    resp, err := http.Get(endpoint)
    latency := time.Since(start).Milliseconds()

    attrs := []any{
        slog.String("operation",  "partner_api_call"),
        slog.String("endpoint",   endpoint),
        slog.Int64("latency_ms",  latency),
    }

    if err != nil {
        log.LogAttrs(ctx, slog.LevelError, "partner call failed",
            append(attrs, slog.Group("error",
                slog.String("type",    "http_error"),
                slog.String("message", err.Error()),
            ))...,
        )
        return
    }

    attrs = append(attrs, slog.Int("status", resp.StatusCode))
    log.LogAttrs(ctx, slog.LevelInfo, "partner call done", attrs...)
}
```

---

## Anomaly Detection Field Mapping

These fields are aggregated per 1-minute window by the detection pipeline.

| Log field | Aggregation | Detection metric | Anomaly detected |
|---|---|---|---|
| `http.latency_ms` | avg, p95 | `avg_latency_ms`, `p95_latency_ms` | Slowdown, partner outage |
| `http.status >= 500` | count / total | `error_rate` | Error burst |
| `http.client_ip` | distinct count | `unique_ips` | DDoS |
| Request count | count per window | `requests_per_min` | Traffic spike |
| `http.resp_bytes` | sum | `bytes_sent_kb` | Data exfiltration |
| `operation=create_order` | count | `orders_per_min` | Order spike / drop |
| `error.type=card_declined` | count | `failed_transactions` | Fraud pattern |
| `operation=partner_api_call` latency | avg | `partner_latency_ms` | Partner outage |
| `http.status=429` | count | `rate_limit_hits` | API abuse |

---

## Rules

> [!important] Non-negotiable
> 1. **Numeric durations always** — `latency_ms: 143` not `"took 143ms"`. ML models need numbers.
> 2. **Consistent field names** — use `latency_ms` everywhere; never mix with `duration` or `elapsed`.
> 3. **One line per request** — emit at request end with all fields collected; no mid-request prints.
> 4. **Always include `trace_id`** — enables cross-service anomaly correlation.
> 5. **Never log secrets** — no passwords, tokens, card numbers, or PII in any field.

> [!tip] Performance
> For services handling > 10k req/s, replace `log/slog` with `zerolog` — it avoids all allocations and produces identical JSON output.

---

## zerolog Alternative

```go
import "github.com/rs/zerolog"

log := zerolog.New(os.Stdout).With().Timestamp().Logger()

// Same structure, zero allocations
log.Info().
    Str("trace_id",  traceID).
    Str("service",   "order-api").
    Int64("latency_ms", latency).
    Int("status",    rw.status).
    Msg("request handled")
```

---

## Log Level Guide

| Level | When to use |
|---|---|
| `DEBUG` | Internal state, only enabled locally |
| `INFO` | Normal operations: request handled, order created |
| `WARN` | Recoverable issues: 4xx errors, retry succeeded, degraded mode |
| `ERROR` | Failures requiring attention: 5xx, panic recovery, external call failed |

> [!warning] Avoid log spam
> Never log inside tight loops or per-item in a batch. Aggregate and emit once at the end.

---

## Related Notes

- [[Anomaly Detection - Log Field Mapping]]
- [[Go - Error Handling Standard]]
- [[Observability - Metrics vs Logs vs Traces]]
