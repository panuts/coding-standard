# Secret Management

---

## What Counts as a Secret

| Type | Examples |
|------|---------|
| Credentials | Database passwords, service account passwords |
| API Keys | Third-party API keys, webhook signing secrets |
| Tokens | OAuth client secrets, JWT signing keys |
| Certificates | TLS private keys, client certificates |
| Encryption Keys | AES keys, KMS key IDs |
| Connection Strings | DSNs containing passwords |

---

## The Golden Rules

1. **Never commit secrets to source control** — not even in private repos.
2. **Never log secrets** — not in debug mode, not "temporarily".
3. **Never hardcode secrets** — not even with a `TODO: move to env`.
4. **Never put secrets in Docker images** — they end up in layer history.
5. **Never share secrets via chat, email, or tickets** — use the secrets manager.

---

## Secrets Manager Usage

### Platform Recommendations

| Environment | Tool |
|------------|------|
| AWS | AWS Secrets Manager (dynamic rotation) or SSM Parameter Store (simpler) |
| GCP | Secret Manager |
| Azure | Azure Key Vault |
| Kubernetes (any cloud) | External Secrets Operator syncing from cloud secrets manager |
| Self-hosted / on-prem | HashiCorp Vault |

### Access Pattern

Applications **never** fetch secrets directly — the platform injects them as environment variables or files at runtime.

```yaml
# Kubernetes — External Secrets Operator
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
spec:
  secretStoreRef:
    name: vault-backend
  target:
    name: order-service-secrets
  data:
    - secretKey: db-password
      remoteRef:
        key: order-service/production
        property: db_password
```

```yaml
# Inject into pod as env var
env:
  - name: DB_PASSWORD
    valueFrom:
      secretKeyRef:
        name: order-service-secrets
        key: db-password
```

---

## Secret Rotation

| Secret Type | Rotation Frequency | Trigger |
|------------|-------------------|---------|
| Database passwords | Every 90 days | Automated via Secrets Manager |
| API keys | Every 180 days | Manually or automated |
| TLS certificates | Before expiry (automate with cert-manager) | 30 days before expiry |
| JWT signing keys | Every 90 days (rolling) | Automated with JWKS |
| Any secret | Immediately | Suspected or confirmed leak |

### Zero-Downtime Rotation Pattern

```
1. Generate new secret
2. Add new secret to the store (keep old secret active)
3. Rolling-deploy applications — they pick up new secret
4. Verify new secret is in use (monitor logs, metrics)
5. Revoke old secret
6. Remove old secret from store
```

---

## Detecting Leaked Secrets

### Pre-Commit Hooks

Install `gitleaks` or `detect-secrets` as a pre-commit hook:

```bash
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.18.0
    hooks:
      - id: gitleaks
```

### CI Scanning

Run secret scanning on every PR and on every push:

```yaml
# GitHub Actions
- name: Scan for secrets
  uses: gitleaks/gitleaks-action@v2
```

### If a Secret Is Leaked

1. **Rotate immediately** — before investigating.
2. Revoke the leaked credential.
3. Audit access logs for the window between leak and rotation.
4. Notify affected parties if the secret granted access to external systems.
5. Determine root cause and add a detection rule to prevent recurrence.

---

## Local Development

- Use `.env` files locally — **never commit them**.
- Commit `.env.example` with all keys and placeholder values.
- Use a development-only secrets store (e.g., local Vault, `direnv`, `1Password CLI`).
- Rotate developer credentials separately from production credentials.

```bash
# .env.example — ALWAYS COMMIT THIS
DB_PASSWORD=REPLACE_WITH_LOCAL_VALUE
PAYMENT_API_KEY=REPLACE_WITH_SANDBOX_KEY
JWT_SIGNING_KEY=REPLACE_WITH_LOCAL_KEY
```

---

## Audit & Compliance

- Enable audit logging in the secrets manager (who accessed what, when).
- Restrict secrets access by service identity (IAM role, Kubernetes ServiceAccount) — not by IP or shared credentials.
- Review access grants quarterly — remove unused permissions.
- Document all secrets in the secrets manager with a description, owner, and rotation schedule.

---

## Related
- [[Authentication-Patterns|Authentication Patterns]]
- [[../Common/Environment-And-Config|Environment & Config]]
- [[OWASP-Top-10|OWASP Top 10 — A02 Cryptographic Failures]]
