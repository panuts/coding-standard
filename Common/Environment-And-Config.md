# Environment & Configuration

Based on **The Twelve-Factor App** methodology.

---

## Core Rule

> Configuration that varies between deployments belongs in environment variables — not in code, not in committed config files.

**Config includes:** database URLs, API keys, feature flags, service URLs, timeouts.
**Not config:** application logic, business rules, static assets.

---

## Environment Variables

### Naming Convention

- `UPPER_SNAKE_CASE`.
- Prefix with service name for shared environments: `ORDER_SERVICE_DB_URL`.
- Group related vars with a common prefix.

```bash
# Database
DB_HOST=localhost
DB_PORT=5432
DB_NAME=orderdb
DB_USER=app
DB_PASSWORD=secret

# External services
PAYMENT_SERVICE_URL=https://payment.internal
PAYMENT_SERVICE_TIMEOUT_MS=5000

# Feature flags
FEATURE_NEW_CHECKOUT_ENABLED=true

# Observability
LOG_LEVEL=info
OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4317
```

### Required vs. Optional

- **Required** vars: fail fast at startup if missing — do not use default values that silently mask misconfiguration.
- **Optional** vars: provide sensible defaults in code, document them.

```go
// Fail fast on missing required config
dbURL := os.Getenv("DB_URL")
if dbURL == "" {
    log.Fatal("DB_URL environment variable is required")
}

// Safe default for optional config
timeoutStr := os.Getenv("REQUEST_TIMEOUT_MS")
if timeoutStr == "" {
    timeoutStr = "5000"
}
```

---

## Config Loading Pattern

### Recommended: Struct-based config with validation at startup

```go
// Go
type Config struct {
    Port        int           `env:"PORT,required"`
    DatabaseURL string        `env:"DB_URL,required"`
    LogLevel    string        `env:"LOG_LEVEL" envDefault:"info"`
    Timeout     time.Duration `env:"REQUEST_TIMEOUT" envDefault:"5s"`
}

func Load() (*Config, error) {
    cfg := &Config{}
    if err := env.Parse(cfg); err != nil {
        return nil, fmt.Errorf("invalid configuration: %w", err)
    }
    return cfg, nil
}
```

```java
// Spring Boot — application.yaml driven by env vars
server:
  port: ${PORT:8080}

spring:
  datasource:
    url: ${DB_URL}                    # required — no default
    username: ${DB_USER}
    password: ${DB_PASSWORD}

app:
  payment:
    url: ${PAYMENT_SERVICE_URL}
    timeout: ${PAYMENT_TIMEOUT_MS:5000}
```

---

## Environments

| Environment | Purpose | Config Source |
|------------|---------|---------------|
| `development` | Local developer machine | `.env` file (not committed) |
| `test` | CI pipeline | CI/CD secrets + `.env.test` |
| `staging` | Pre-production verification | Secrets manager |
| `production` | Live traffic | Secrets manager |

### .env Files

- `.env` — local defaults, **never committed**.
- `.env.example` — template with all keys, dummy values — **commit this**.
- `.env.test` — test-only values, may be committed if no secrets.

```bash
# .env.example — COMMIT THIS
DB_HOST=localhost
DB_PORT=5432
DB_NAME=orderdb
DB_USER=app
DB_PASSWORD=REPLACE_ME_DO_NOT_COMMIT

PAYMENT_SERVICE_URL=https://sandbox.payment.example.com
LOG_LEVEL=debug
```

---

## Secret Management

Never store real secrets in:
- Source code
- Committed config files
- Docker images
- CI/CD logs

### Use a Secrets Manager

| Platform | Tool |
|---------|------|
| AWS | AWS Secrets Manager / Parameter Store |
| GCP | Secret Manager |
| Azure | Key Vault |
| Self-hosted | HashiCorp Vault |
| Kubernetes | External Secrets Operator + Vault/cloud |

### Injection Pattern

Secrets are injected as environment variables at runtime by the platform — the application reads them the same way as non-secret config.

```yaml
# Kubernetes — inject from Secret
env:
  - name: DB_PASSWORD
    valueFrom:
      secretKeyRef:
        name: order-service-secrets
        key: db-password
```

### Rotation
- Rotate all secrets at minimum annually.
- Rotate immediately on suspected leak — rotate first, investigate second.
- Applications must support zero-downtime rotation (read new secret without restart where possible).

---

## Feature Flags

- Use environment variables for simple on/off flags: `FEATURE_X_ENABLED=true`.
- Use a feature flag service (LaunchDarkly, Unleash, Flagsmith) for gradual rollouts, A/B tests, or user-segment targeting.
- Name flags clearly: `FEATURE_<NAME>_ENABLED`.
- Remove flags once the feature is fully rolled out — don't let them accumulate.

---

## Config Validation Checklist (Startup)

At startup, validate:
- All required env vars are present and non-empty.
- URLs are valid and reachable (liveness check).
- DB connection can be established.
- Secrets are accessible from the secrets manager.

Fail hard with a clear error if validation fails — a misconfigured service that starts silently will cause harder-to-debug failures later.

---

## Related
- [[../Security/Secret-Management|Secret Management]]
- [[Database-Convention|Database Convention]]
- [[Observability|Observability — Health Checks]]
