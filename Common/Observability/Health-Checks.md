# Health Checks

---

## Endpoints

Every service must expose three health check endpoints:

| Endpoint | Purpose | Used By |
|----------|---------|---------|
| `GET /health/live` | Is the process alive? | Kubernetes `livenessProbe` — restarts the pod if this fails |
| `GET /health/ready` | Is the service ready to receive traffic? | Kubernetes `readinessProbe` — removes pod from load balancer if this fails |
| `GET /health/startup` | Has the service finished initializing? | Kubernetes `startupProbe` — delays liveness checks until startup completes |

---

## Probe Behaviour

| Service State | Liveness `/live` | Readiness `/ready` |
|--------------|------------------|--------------------|
| Fully healthy | `200 UP` | `200 UP` |
| Degraded (non-critical dependency down) | `200 UP` | `200 UP` — still serve traffic |
| Critical dependency down (DB unreachable) | `200 UP` — keep process alive | `503 DOWN` — stop sending traffic |
| Starting up | `200 UP` | `503 DOWN` |
| Deadlocked / OOM | `503 DOWN` — trigger restart | `503 DOWN` |

**Key rule:** Liveness should almost always return `200`. Only return non-200 for liveness when the process itself is broken and a restart will actually help. Returning 503 on liveness for a downstream outage causes unnecessary restarts.

---

## Response Format

```json
{
  "status": "UP",
  "checks": {
    "database":    { "status": "UP",      "responseTimeMs": 5 },
    "cache":       { "status": "UP",      "responseTimeMs": 1 },
    "kafka":       { "status": "DEGRADED","responseTimeMs": 320, "details": "lag=4200" },
    "paymentApi":  { "status": "DOWN",    "error": "connection timeout after 3000ms" }
  }
}
```

### Status Values

| Status | Meaning |
|--------|---------|
| `UP` | Component is healthy |
| `DEGRADED` | Component is available but operating below normal (high latency, elevated error rate) |
| `DOWN` | Component is unavailable |

### HTTP Status Codes

| Aggregate Status | HTTP Code |
|-----------------|-----------|
| All `UP` | `200` |
| Any `DEGRADED`, all critical `UP` | `200` |
| Any critical `DOWN` | `503` |

---

## What to Check

### Readiness Probe Checks (critical path only)

| Check | Description |
|-------|-------------|
| Database | Can we connect and execute a lightweight query (`SELECT 1`)? |
| Cache (if required for serving) | Can we connect to Redis? |
| Required downstream services | Can we reach services we synchronously depend on? |
| Message broker (if required for serving) | Is Kafka/RabbitMQ reachable? |

### Do NOT include in readiness

- Optional / non-critical dependencies.
- External third-party APIs (their outage should not stop your pod serving traffic).
- Checks that are slow or expensive — keep total check time < 1 second.

---

## Liveness Probe Checks

Keep it minimal — only check if the process itself is functional:

- Is the event loop / thread pool responsive?
- Is there a deadlock?

If the process is alive and responding to HTTP requests, liveness is `UP`.

---

## Kubernetes Configuration

```yaml
livenessProbe:
  httpGet:
    path: /health/live
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 30
  failureThreshold: 3
  timeoutSeconds: 5

readinessProbe:
  httpGet:
    path: /health/ready
    port: 8080
  initialDelaySeconds: 5
  periodSeconds: 10
  failureThreshold: 3
  timeoutSeconds: 5

startupProbe:
  httpGet:
    path: /health/startup
    port: 8080
  failureThreshold: 30      # 30 × 10s = 5 minutes max startup time
  periodSeconds: 10
```

---

## Security

- Health endpoints must **not** require authentication — the probe infrastructure can't authenticate.
- Health endpoints must **not** expose sensitive data (connection strings, credentials, internal IPs).
- Restrict `/health` to internal network only (not exposed via the public API Gateway).

```yaml
# Nginx — expose health only on internal network
location /health {
    allow 10.0.0.0/8;
    deny all;
}
```

---

## Related
- [[Metrics|Metrics]] — expose `/metrics` endpoint alongside health
- [[Alerting|Alerting]] — alert on readiness probe failures
- [[../../Architecture/Microservice-Architecture|Microservice Architecture]]
