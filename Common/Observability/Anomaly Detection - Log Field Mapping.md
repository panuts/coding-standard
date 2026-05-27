---
tags:
  - anomaly-detection
  - observability
  - logging
  - ml
created: 2026-05-22
related:
  - "[[Go - Structured Logging Standard]]"
---

# Anomaly Detection — Log Field Mapping

> [!abstract] Purpose
> Reference for how raw log fields emitted by services are aggregated into features consumed by the ML anomaly detection models.
> See [[Go - Structured Logging Standard]] for how to emit these fields correctly.

---

## Pipeline Architecture

> [!important] Key distinction
> Features like `requests_per_min` and `avg_latency_ms` are **not emitted directly** by your application. They are **derived** by aggregating many raw log lines over a 1-minute window.

```
Go service                 Log Aggregator                  ML Model
──────────                 ──────────────                  ────────
{"http":{"latency_ms":143, ──►  1-min window  ──►  requests_per_min: 102
  "status":200, ...}}            count             avg_latency_ms:  145
{"http":{"latency_ms":891,       mean latency      p95_latency_ms:  320
  "status":500, ...}}            p95 latency       error_rate:      0.14
{"http":{"latency_ms":95,        distinct IPs      unique_ips:      47
  "status":200, ...}}            error count       bytes_sent_kb:   9182
...N more lines...          ──────────────
                            1 row per minute
```

The **simulator** (`simulator/generator.py`) skips the raw log step and directly produces the aggregated rows — valid for training the ML model, but in production you need the aggregator stage.

The **aggregator** (`aggregator/log_aggregator.py`) handles this: feed it raw JSON log lines and it produces DataFrames in the exact same schema.

```python
from aggregator.log_aggregator import LogAggregator

agg = LogAggregator(window_minutes=1)
agg.ingest_file("app.log")          # or ingest_lines() for streaming
dfs = agg.to_dataframes()           # same schema as simulator output
# dfs["web_logs"], dfs["business_events"], dfs["external_events"]
```

---

## Aggregation Window

All fields are aggregated over **1-minute tumbling windows** before being scored by the detection models.

---

## Web / HTTP Source

| Raw log field | Aggregation | Feature name | Notes |
|---|---|---|---|
| `http.latency_ms` | mean | `avg_latency_ms` | |
| `http.latency_ms` | p95 | `p95_latency_ms` | |
| `http.status >= 500` | count ÷ total | `error_rate` | Range 0–1 |
| `http.client_ip` | distinct count | `unique_ips` | Low value → DDoS |
| request count | count | `requests_per_min` | |
| `http.resp_bytes` | sum ÷ 1024 | `bytes_sent_kb` | |

### Anomaly Types Detected

| Pattern | Signal |
|---|---|
| `requests_per_min` spike + low `unique_ips` | DDoS |
| `error_rate` > 0.15 | Error burst |
| `avg_latency_ms` × 3+ | Slowdown / degradation |
| `requests_per_min` spike + normal `unique_ips` | Organic traffic spike |

---

## System Metrics Source

Collected via Prometheus node-exporter or similar — not from app logs.

| Metric | Feature name | Notes |
|---|---|---|
| CPU usage % | `cpu_percent` | |
| Memory used % | `memory_percent` | Steady climb = memory leak |
| Disk read+write MB/s | `disk_io_mbps` | |
| Network ingress KB/s | `network_in_kbps` | |
| Network egress KB/s | `network_out_kbps` | |

---

## Business Events Source

| Raw log field | Aggregation | Feature name | Notes |
|---|---|---|---|
| `operation=create_order` | count | `orders_per_min` | |
| `amount` on create_order | mean | `avg_order_value` | Sudden drop = fraud |
| `error.type=card_declined` | count | `failed_transactions` | |
| active session count | gauge | `active_sessions` | |
| `operation=signup` | count | `new_signups` | |

### Anomaly Types Detected

| Pattern | Signal |
|---|---|
| `failed_transactions` spike + low `avg_order_value` | Fraud / card testing |
| `orders_per_min` → near zero | Revenue drop / outage |
| `active_sessions` collapse | Session store failure |

---

## External Events Source

| Raw log field | Aggregation | Feature name | Notes |
|---|---|---|---|
| `operation=partner_api_call` count | count | `api_calls_per_min` | |
| `latency_ms` on partner calls | mean | `partner_latency_ms` | |
| partner `status >= 500` | count ÷ total | `external_error_rate` | |
| `http.status=429` received | count | `rate_limit_hits` | |
| `operation=webhook_deliver` | count | `webhook_deliveries` | |
| webhook delivery failures | count | `webhook_failures` | |

### Anomaly Types Detected

| Pattern | Signal |
|---|---|
| `partner_latency_ms` spike + `external_error_rate` spike | Partner outage |
| `api_calls_per_min` spike + `rate_limit_hits` spike | API abuse / misconfigured client |
| `webhook_failures` spike | Downstream consumer issue |

---

## ML Models

Three models run in ensemble — each scores 0–1 (higher = more anomalous):

| Model | Strength | Weight |
|---|---|---|
| Isolation Forest | Statistical outliers, point anomalies | 35% |
| One-Class SVM | Boundary-based novelty detection | 30% |
| LSTM Autoencoder | Temporal pattern deviations | 35% |

Final score = weighted average. Alert threshold: **0.62**

---

## Related Notes

- [[Go - Structured Logging Standard]]
- [[Observability - Metrics vs Logs vs Traces]]
