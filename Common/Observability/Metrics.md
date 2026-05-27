# Metrics

---

## Standard

Use **Prometheus** exposition format (or a compatible SDK: Micrometer for Java, `prometheus/client_golang` for Go).

Export to **Prometheus + Grafana** or a compatible platform (Datadog, CloudWatch, VictoriaMetrics).

---

## Metric Types

| Type | Description | Example |
|------|-------------|---------|
| **Counter** | Monotonically increasing value; only goes up | Total requests, errors |
| **Gauge** | Value that can go up or down | Active connections, queue depth, memory |
| **Histogram** | Samples observations into configurable buckets; exposes `_count`, `_sum`, `_bucket` | Request duration, payload size |
| **Summary** | Like histogram but calculates quantiles client-side | Use histograms instead — summaries can't be aggregated across instances |

**Prefer histograms over summaries** in a distributed system — you can aggregate histograms across replicas; summaries are per-process only.

---

## Naming Convention

```
<namespace>_<subsystem>_<name>_<unit>

# Examples
http_server_requests_total
http_server_request_duration_seconds
db_query_duration_seconds
cache_hits_total
order_placed_total
jvm_memory_used_bytes
kafka_consumer_lag_records
```

### Naming Rules

| Rule | Good | Bad |
|------|------|-----|
| `_total` suffix for counters | `requests_total` | `requests`, `request_count` |
| Base unit suffix for histograms/gauges | `duration_seconds`, `size_bytes` | `duration_ms`, `size_kb` |
| Use base units (seconds, bytes) | `latency_seconds` | `latency_ms` |
| `snake_case` only | `http_request_duration` | `httpRequestDuration` |
| Labels are low cardinality | `status_code`, `method` | `user_id`, `order_id` |
| Describe what is measured | `db_query_duration_seconds` | `db_time` |

---

## Labels (Dimensions)

Labels add dimensions to a metric. Keep them **low cardinality** — a label with unbounded values (user IDs, order IDs, URLs with path params) causes a cardinality explosion that crashes Prometheus.

### Good Labels
```
method="GET"
status_code="200"
path="/v1/orders"          # template path, not actual: /v1/orders/{id}
service="inventory-service"
region="us-east-1"
db_operation="SELECT"
table="orders"
```

### Bad Labels (high cardinality)
```
user_id="usr_abc123"       # unbounded
order_id="ord_xyz789"      # unbounded
url="/v1/orders/ord_xyz789" # actual path with ID
```

---

## Mandatory Metrics — Every Service

| Metric | Type | Labels | Description |
|--------|------|--------|-------------|
| `http_server_requests_total` | Counter | `method`, `path`, `status_code` | Total HTTP requests handled |
| `http_server_request_duration_seconds` | Histogram | `method`, `path` | Request latency distribution |
| `http_server_requests_in_flight` | Gauge | — | Concurrent active requests |
| `db_query_duration_seconds` | Histogram | `operation`, `table` | DB query latency |
| `db_pool_connections_active` | Gauge | — | Active DB connections |
| `db_pool_connections_max` | Gauge | — | Max DB connection pool size |
| `external_http_requests_total` | Counter | `service`, `method`, `status_code` | Outgoing HTTP calls |
| `external_http_request_duration_seconds` | Histogram | `service`, `method` | Outgoing call latency |
| `errors_total` | Counter | `type`, `code` | Application errors by type |
| `cache_hits_total` | Counter | `cache` | Cache hit count |
| `cache_misses_total` | Counter | `cache` | Cache miss count |

---

## Business Metrics

Track key business events alongside technical metrics:

```
order_placed_total{channel="web"}
order_placed_total{channel="mobile"}
order_failed_total{reason="payment_declined"}
order_value_total_dollars              # sum of order values (counter)
payment_processed_total{status="success"}
payment_processed_total{status="failed"}
```

---

## Histogram Buckets

Choose buckets appropriate to the operation being measured.

```
# HTTP request latency (milliseconds in seconds)
[0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1, 2.5, 5, 10]

# DB query latency
[0.001, 0.005, 0.01, 0.05, 0.1, 0.5, 1, 5]

# Message processing latency
[0.01, 0.05, 0.1, 0.5, 1, 5, 10, 30]
```

---

## SLI / SLO with RED Method

Define SLOs using the **RED method** (Rate, Errors, Duration):

| SLI | Prometheus Query | Typical SLO |
|-----|-----------------|-------------|
| **R**ate | `rate(http_server_requests_total[5m])` | Informational |
| **E**rror rate | `rate(http_server_requests_total{status_code=~"5.."}[5m]) / rate(http_server_requests_total[5m])` | < 0.1% over 30 days |
| **D**uration p99 | `histogram_quantile(0.99, rate(http_server_request_duration_seconds_bucket[5m]))` | < 500ms |

### USE Method (for infrastructure / resources)

| SLI | Description |
|-----|-------------|
| **U**tilization | % time the resource is busy |
| **S**aturation | How much extra work is queued |
| **E**rrors | Error rate on the resource |

---

## Prometheus Query Examples

```promql
# Request rate (per second, 5m window)
rate(http_server_requests_total[5m])

# Error rate (%)
100 * rate(http_server_requests_total{status_code=~"5.."}[5m])
      / rate(http_server_requests_total[5m])

# p99 latency
histogram_quantile(0.99,
  sum by (le, path) (rate(http_server_request_duration_seconds_bucket[5m]))
)

# Cache hit ratio
rate(cache_hits_total[5m]) / (rate(cache_hits_total[5m]) + rate(cache_misses_total[5m]))

# DB pool saturation
db_pool_connections_active / db_pool_connections_max
```

---

## Related
- [[Alerting|Alerting]] — turning metrics into alerts
- [[Tracing|Tracing]] — correlating metrics with traces
- [[coding-standard/Common/Observability/_Index|Observability Index]]
