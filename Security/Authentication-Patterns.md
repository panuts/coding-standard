# Authentication Patterns

---

## Choosing the Right Pattern

| Scenario | Recommended Pattern |
|----------|-------------------|
| User-facing web/mobile app | OAuth 2.0 + OIDC (Authorization Code + PKCE) |
| Machine-to-machine (service account) | OAuth 2.0 Client Credentials |
| Third-party API access | OAuth 2.0 Authorization Code |
| Internal service-to-service | mTLS or short-lived JWT (signed by internal CA) |
| Simple public API | API Key |
| CLI tools | OAuth 2.0 Device Flow |

---

## OAuth 2.0 Flows

### Authorization Code + PKCE (Web & Mobile)

Used when a user authenticates via a browser.

```
1. App generates code_verifier (random) + code_challenge = SHA256(code_verifier)
2. Redirect user to:
   GET /authorize?response_type=code
               &client_id=<id>
               &redirect_uri=<uri>
               &scope=openid profile
               &state=<random>
               &code_challenge=<challenge>
               &code_challenge_method=S256

3. User authenticates → auth server redirects to redirect_uri?code=<auth_code>

4. App exchanges code for tokens:
   POST /token
   grant_type=authorization_code
   &code=<auth_code>
   &redirect_uri=<uri>
   &code_verifier=<verifier>
   &client_id=<id>

5. Receive access_token + refresh_token + id_token
```

**Always use PKCE** — prevents code interception attacks. Required for public clients (SPA, mobile).

### Client Credentials (Service-to-Service)

```
POST /token
grant_type=client_credentials
&client_id=<service-id>
&client_secret=<secret>
&scope=orders:read

→ { "access_token": "...", "token_type": "Bearer", "expires_in": 3600 }
```

- Use for automated services with no user context.
- Rotate client secrets regularly; prefer mTLS for highest security.

---

## JWT (JSON Web Tokens)

### Structure

```
header.payload.signature

Header:  { "alg": "RS256", "typ": "JWT", "kid": "key-id-1" }
Payload: {
  "iss": "https://auth.example.com",
  "sub": "usr_abc123",
  "aud": ["order-service", "payment-service"],
  "exp": 1703001600,
  "iat": 1703000600,
  "jti": "unique-token-id",
  "scope": "orders:read orders:write"
}
Signature: RS256(base64url(header) + "." + base64url(payload), private_key)
```

### Validation Checklist (Server-Side)

Every service receiving a JWT must verify:

- [ ] Signature is valid (using the issuer's public key fetched from JWKS endpoint)
- [ ] `alg` matches expected algorithm — reject `none`
- [ ] `exp` has not passed (allow ≤ 30s clock skew)
- [ ] `nbf` (not before) has passed, if present
- [ ] `iss` matches the expected issuer
- [ ] `aud` contains this service's identifier
- [ ] `jti` not in revocation list (if implementing token revocation)

### Signing Algorithm

| Algorithm | Type | Use When |
|-----------|------|----------|
| `RS256` | Asymmetric (RSA) | Multiple services consume the token (share public key only) |
| `ES256` | Asymmetric (EC) | Same as RS256, smaller key size |
| `HS256` | Symmetric (HMAC) | Single service issues and consumes (shared secret risk) |

**Prefer RS256 or ES256** in a microservices environment.

### Token Lifetimes

| Token | Recommended TTL |
|-------|----------------|
| Access token | 15–60 minutes |
| Refresh token | 7–30 days (sliding) |
| ID token | Same as access token |
| API key | Long-lived, but rotatable |

### JWKS Endpoint

Expose a JWKS endpoint so consuming services can dynamically rotate keys:

```
GET https://auth.example.com/.well-known/jwks.json
→ {
    "keys": [
      { "kty": "RSA", "kid": "key-id-1", "use": "sig", "n": "...", "e": "AQAB" }
    ]
  }
```

---

## API Keys

Use for server-to-server or developer/third-party access.

### Key Format

```
<prefix>_<random-base62-string>

sk_live_<random-base62-string>   # secret key
pk_live_<random-base62-string>   # public key
```

- Prefix indicates environment: `sk_live_`, `sk_test_`.
- Store only the **hash** (bcrypt or SHA-256) in the database — never the plaintext key.
- Show the key to the user **once** at creation time only.

### API Key Storage

```sql
CREATE TABLE api_keys (
    id          BIGSERIAL PRIMARY KEY,
    key_hash    TEXT NOT NULL UNIQUE,    -- SHA-256(key)
    key_prefix  TEXT NOT NULL,           -- First 8 chars for display (sk_live_4T...)
    user_id     BIGINT REFERENCES users(id),
    name        TEXT,                    -- Human label: "Production webhook key"
    scopes      TEXT[],                  -- Granted permissions
    expires_at  TIMESTAMPTZ,
    last_used_at TIMESTAMPTZ,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    revoked_at  TIMESTAMPTZ
);
```

---

## Session Management

- Generate a **new session ID** after login (session fixation prevention).
- Set session cookies with: `HttpOnly; Secure; SameSite=Strict`.
- Session timeout: 30 minutes idle, 8 hours absolute.
- Invalidate session on logout — do not rely on expiry alone.
- Store sessions server-side (Redis) for distributed environments.

```http
Set-Cookie: sessionId=abc123; HttpOnly; Secure; SameSite=Strict; Path=/; Max-Age=1800
```

---

## Multi-Factor Authentication (MFA)

- Enforce MFA for admin accounts and sensitive operations.
- Support TOTP (RFC 6238) as the minimum — Google Authenticator compatible.
- Support WebAuthn (FIDO2) as the preferred strong factor.
- Provide recovery codes (one-time use, stored hashed).
- Step-up authentication: require fresh MFA for high-risk actions regardless of session age.

---

## Password Policy

- Minimum 12 characters; no maximum below 64.
- Check against breach databases (HIBP API) on registration and password change.
- Allow all printable ASCII; support passphrases.
- Do **not** expire passwords on a schedule — only on suspected compromise.
- Hash with **Argon2id** (preferred), bcrypt (work factor ≥ 12), or scrypt.

---

## Related
- [[Secure-API|Secure API Design]]
- [[Secret-Management|Secret Management]]
- [[OWASP-Top-10|OWASP Top 10 — A07 Authentication Failures]]
