# Alerting

---

## Core Philosophy

> **Alert on symptoms, not causes.**

A symptom is something the user experiences (high error rate, slow responses). A cause is an internal state (CPU high, connection pool exhausted). Alert on symptoms first — the cause is what you investigate once paged.

```yaml
# Good — symptom-based, user-facing impact
alert: HighErrorRate
expr: >
  rate(http_server_requests_total{status_code=~"5.."}[5m])
  / rate(http_server_requests_total[5m]) > 0.01
for: 5m

# Avoid as primary alert — cause-based (investigate after symptom fires)
alert: DatabaseConnectionPoolExhausted
expr: db_pool_connections_active / db_pool_connections_max > 0.9
```

---

## Alert Severity Levels

| Severity | Who Gets Paged | Response Time | Example Condition |
|----------|---------------|---------------|-------------------|
| `critical` | On-call engineer (immediate, any time) | < 15 minutes | Error rate > 1%, p99 latency > 2s, service down |
| `warning` | Team notification (business hours) | < 4 hours | Error rate > 0.1%, p99 > 500ms, disk > 80% |
| `info` | Dashboard / ticket (no page) | Best effort | Approaching soft limit, deprecated API usage |

---

## Standard Alerts — Every Service

### Error Rate

```yaml
- alert: HighErrorRate
  expr: >
    rate(http_server_requests_total{status_code=~"5.."}[5m])
    / rate(http_server_requests_total[5m]) > 0.01
  for: 5m
  labels:
    severity: critical
  annotations:
    summary: "High 5xx error rate on {{ $labels.service }}"
    description: "Error rate is {{ $value | humanizePercentage }} over the last 5 minutes."

- alert: ElevatedErrorRate
  expr: >
    rate(http_server_requests_total{status_code=~"5.."}[5m])
    / rate(http_server_requests_total[5m]) > 0.001
  for: 15m
  labels:
    severity: warning
```

### Latency

```yaml
- alert: HighLatencyP99
  expr: >
    histogram_quantile(0.99,
      sum by (le, service) (rate(http_server_request_duration_seconds_bucket[5m]))
    ) > 2
  for: 5m
  labels:
    severity: critical
  annotations:
    summary: "p99 latency above 2s on {{ $labels.service }}"

- alert: ElevatedLatencyP99
  expr: >
    histogram_quantile(0.99,
      sum by (le, service) (rate(http_server_request_duration_seconds_bucket[5m]))
    ) > 0.5
  for: 10m
  labels:
    severity: warning
```

### Service Availability

```yaml
- alert: ServiceDown
  expr: up{job="your-service"} == 0
  for: 1m
  labels:
    severity: critical
  annotations:
    summary: "Service {{ $labels.instance }} is down"

- alert: PodRestartingFrequently
  expr: rate(kube_pod_container_status_restarts_total[15m]) > 0.1
  for: 5m
  labels:
    severity: warning
```

### Saturation

```yaml
- alert: HighDatabaseConnectionUtilization
  expr: db_pool_connections_active / db_pool_connections_max > 0.8
  for: 5m
  labels:
    severity: warning

- alert: HighMemoryUsage
  expr: >
    container_memory_working_set_bytes
    / container_spec_memory_limit_bytes > 0.9
  for: 10m
  labels:
    severity: warning
```

---

## Alert Quality Guidelines

### Avoid Alert Fatigue

- Every alert that fires must be **actionable** — if the responder can't do anything, remove the alert.
- Tune `for` duration — a 1-minute spike should not page anyone.
- Review and prune alerts quarterly. If an alert hasn't fired in 6 months, either the system is healthy or the alert is wrong.

### Runbooks

Every `critical` alert must have a linked **runbook** (a document explaining what the alert means, likely causes, and investigation steps).

```yaml
annotations:
  summary: "High error rate on order-service"
  runbook: "https://wiki.example.com/runbooks/order-service-high-error-rate"
```

### Alert Grouping

Group related alerts to avoid a flood of individual notifications during an incident.

```yaml
# Alertmanager grouping
route:
  group_by: ['alertname', 'service']
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h
```

---

## SLO-Based Alerting (Multi-Window, Multi-Burn-Rate)

More sophisticated than simple threshold alerts — burns down an error budget.

```yaml
# Fast burn — 2% of monthly budget consumed in 1 hour (critical)
- alert: SLOErrorBudgetFastBurn
  expr: >
    rate(http_server_requests_total{status_code=~"5.."}[1h])
    / rate(http_server_requests_total[1h]) > 14.4 * 0.001
  for: 2m
  labels:
    severity: critical

# Slow burn — 5% of monthly budget consumed in 6 hours (warning)
- alert: SLOErrorBudgetSlowBurn
  expr: >
    rate(http_server_requests_total{status_code=~"5.."}[6h])
    / rate(http_server_requests_total[6h]) > 6 * 0.001
  for: 15m
  labels:
    severity: warning
```

---

## Notification Routing

| Severity | Channel |
|----------|---------|
| `critical` | PagerDuty / OpsGenie → phone call or SMS |
| `warning` | Slack `#alerts-warning` channel |
| `info` | Slack `#alerts-info` channel or ticket created |

---

## Related
- [[Metrics|Metrics]] — the Prometheus queries alerts are built on
- [[Health-Checks|Health Checks]] — readiness probe failures can trigger alerts
- [[Logging|Logging]] — log-based alerting for error patterns
