# Secure API Design

## Authentication & Authorization

### Use Strong Authentication
- Prefer **OAuth 2.0 + OIDC** for user-facing APIs; use **API keys** or **mTLS** for service-to-service.
- Always use **HTTPS/TLS 1.2+**. Never transmit credentials over plain HTTP.
- Store secrets in environment variables or a secrets manager (Vault, AWS Secrets Manager). Never hardcode.

### Token Handling
- Use short-lived **JWT access tokens** (15–60 min) with a separate **refresh token** flow.
- Validate every claim: `iss`, `aud`, `exp`, `nbf`.
- Sign JWTs with RS256 (asymmetric) rather than HS256 when multiple services consume the token.
- Invalidate tokens on logout by maintaining a deny-list or using opaque tokens backed by a store.

### Least Privilege
- Scope permissions narrowly — each token/API key should only grant what the caller needs.
- Separate read vs. write scopes explicitly (`read:orders`, `write:orders`).

---

## Input Validation

- **Validate and sanitize** all inputs: type, length, format, range.
- Use an allow-list (whitelist), not a deny-list (blacklist).
- Reject unexpected fields — do not silently ignore them (mass-assignment risk).
- Validate Content-Type headers; reject unexpected media types.
- Limit payload size (e.g., 1 MB) to prevent resource exhaustion.

---

## Rate Limiting & Throttling

- Apply rate limits per user/API key/IP at the API gateway or middleware layer.
- Return `429 Too Many Requests` with a `Retry-After` header.
- Implement tiered limits: burst (per second) and sustained (per hour/day).
- Use exponential back-off recommendations in error responses.

---

## Transport Security

| Requirement | Standard |
|---|---|
| Minimum TLS version | TLS 1.2 (prefer 1.3) |
| Cipher suites | ECDHE + AES-GCM / ChaCha20-Poly1305 |
| HSTS header | `Strict-Transport-Security: max-age=31536000; includeSubDomains` |
| Certificate pinning | Mobile/embedded clients |

---

## Sensitive Data Handling

- Never log passwords, tokens, PII, or card numbers.
- Mask sensitive fields in logs: show only last 4 digits, truncate tokens.
- Encrypt sensitive data at rest (AES-256) and in transit (TLS).
- Apply field-level encryption for highly sensitive fields (SSN, card number).
- Return only the data the caller is authorized to see — apply object-level and field-level authorization checks.

---

## Error Handling

- Return generic error messages to clients; log detailed errors server-side only.
- Do NOT expose stack traces, SQL errors, or internal paths in API responses.
- Use consistent error schema (see [[../Common/Standard-Http-Response|Standard HTTP Response]]).

```json
{
  "error": {
    "code": "UNAUTHORIZED",
    "message": "Authentication is required to access this resource."
  }
}
```

---

## API Versioning & Deprecation

- Version all public APIs: `/v1/`, `/v2/` in the URL path or via `Accept` header.
- Announce deprecation with `Deprecation` and `Sunset` response headers.
- Maintain backward compatibility within a major version.

---

## Security Headers

See [[../Common/Standard-Http-Headers|Standard HTTP Headers]] for the full list.

Key headers for APIs:

```
Content-Security-Policy: default-src 'none'
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Cache-Control: no-store
```

---

## Secrets & Configuration

- Never commit secrets to source control.
- Use `.env` files locally; inject secrets via environment variables or a secrets manager in production.
- Rotate API keys and credentials regularly (at minimum annually; immediately on suspected leak).
- Scan repos with tools like `truffleHog`, `gitleaks` in CI.

---

## Audit Logging

Log the following for every authenticated API call:
- Timestamp (UTC, ISO 8601)
- Request ID (correlation ID)
- Caller identity (user ID, service account)
- Endpoint + HTTP method
- Response status code
- IP address (anonymized if PII-regulated)

---

## Related
- [[OWASP-Top-10|OWASP Top 10]]
- [[../Common/Standard-Http-Headers|Standard HTTP Headers]]
- [[../Common/Standard-Http-Response|Standard HTTP Response]]
