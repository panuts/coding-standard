# OWASP Top 10 (2021)

Reference: https://owasp.org/Top10/

---

## A01 – Broken Access Control

**Risk:** Users can act outside their intended permissions.

**Prevention:**
- Enforce access control server-side; never trust client-supplied roles or IDs.
- Deny by default — reject unless explicitly permitted.
- Apply object-level authorization on every resource lookup (e.g., validate that `/orders/123` belongs to the requesting user).
- Log and alert on access control failures.
- Invalidate session tokens on logout.

---

## A02 – Cryptographic Failures

**Risk:** Sensitive data exposed due to weak or absent encryption.

**Prevention:**
- Identify data that requires protection at rest and in transit.
- Do not use MD5, SHA-1, or DES; use AES-256 and SHA-256/SHA-3.
- Use bcrypt, scrypt, or Argon2 for password hashing — never store plain text or reversible hashes.
- Enforce HTTPS/TLS 1.2+; use HSTS.
- Disable caching for responses containing sensitive data (`Cache-Control: no-store`).

---

## A03 – Injection

**Risk:** Untrusted data is sent to an interpreter (SQL, OS, LDAP, etc.).

**Prevention:**
- Use parameterized queries / prepared statements — never concatenate user input into SQL.
- Use an ORM but still validate inputs.
- Validate, filter, and escape all user-supplied input.
- Apply least-privilege to database accounts.
- Use stored procedures with care — they are not inherently safe.

```java
// Safe — parameterized
PreparedStatement stmt = conn.prepareStatement("SELECT * FROM users WHERE id = ?");
stmt.setInt(1, userId);

// Unsafe — string concatenation
String query = "SELECT * FROM users WHERE id = " + userId;
```

---

## A04 – Insecure Design

**Risk:** Missing or ineffective security controls by design, not implementation bugs.

**Prevention:**
- Use threat modeling (STRIDE) during design phase.
- Define and enforce security requirements alongside functional requirements.
- Apply security design patterns: layered defense, fail-safe defaults, separation of privilege.
- Conduct security-focused design reviews before implementation.

---

## A05 – Security Misconfiguration

**Risk:** Insecure default configs, open cloud storage, verbose error messages, unnecessary features.

**Prevention:**
- Harden all environments; remove default credentials immediately.
- Disable unused features, ports, services, pages, accounts.
- Keep software updated and patched.
- Review cloud storage bucket/blob permissions — default to private.
- Disable directory listing on web servers.
- Send security headers (see [[../Common/Standard-Http-Headers|Standard HTTP Headers]]).

---

## A06 – Vulnerable and Outdated Components

**Risk:** Running libraries, frameworks, or OS components with known vulnerabilities.

**Prevention:**
- Maintain a software bill of materials (SBOM).
- Monitor CVE databases and vendor advisories continuously.
- Use dependency scanning in CI: `OWASP Dependency-Check`, `Snyk`, `Dependabot`.
- Remove unused dependencies.
- Only download packages from official registries; verify checksums/signatures.

---

## A07 – Identification and Authentication Failures

**Risk:** Weak authentication allows account compromise.

**Prevention:**
- Enforce multi-factor authentication (MFA).
- Prohibit default, weak, or well-known passwords; check against breach databases (Have I Been Pwned).
- Implement rate limiting and account lockout for failed logins.
- Use secure session management: generate new session IDs after login, invalidate on logout.
- Never expose session IDs in URLs.

---

## A08 – Software and Data Integrity Failures

**Risk:** Code or data from untrusted sources without integrity verification (CI/CD pipeline attacks, insecure deserialization).

**Prevention:**
- Verify digital signatures on software packages and updates.
- Ensure CI/CD pipelines have proper access control and integrity checks.
- Do not deserialize untrusted data; if required, validate/sanitize strictly.
- Use a software supply chain security tool (Sigstore, SLSA).

---

## A09 – Security Logging and Monitoring Failures

**Risk:** Insufficient logging prevents detection and response to breaches.

**Prevention:**
- Log authentication events (success and failure), access control failures, and input validation failures.
- Ensure logs include enough context (timestamp, user, IP, endpoint, result).
- Store logs in a tamper-resistant, centralized system (SIEM).
- Set up alerts for suspicious patterns (brute force, privilege escalation).
- Test detection capabilities regularly.

---

## A10 – Server-Side Request Forgery (SSRF)

**Risk:** The server fetches a remote resource based on user-supplied URL, allowing internal network access.

**Prevention:**
- Validate and sanitize all client-supplied URLs.
- Use an allow-list of permitted domains/IP ranges.
- Disable HTTP redirections or validate the final destination.
- Do not expose raw error messages that reveal internal network topology.
- Isolate the service that performs remote fetching; apply network-level controls.

---

## Quick Reference Matrix

| # | Name | Key Control |
|---|------|-------------|
| A01 | Broken Access Control | Server-side authZ checks on every request |
| A02 | Cryptographic Failures | TLS, AES-256, Argon2 for passwords |
| A03 | Injection | Parameterized queries, input validation |
| A04 | Insecure Design | Threat modeling, security requirements |
| A05 | Security Misconfiguration | Hardened defaults, remove unused features |
| A06 | Vulnerable Components | Dependency scanning in CI, SBOM |
| A07 | Auth Failures | MFA, rate limiting, secure sessions |
| A08 | Integrity Failures | Signature verification, secure CI/CD |
| A09 | Logging Failures | Centralized logs, alerting, SIEM |
| A10 | SSRF | URL allow-lists, network isolation |

---

## Related
- [[Secure-API|Secure API Design]]
- [[../Common/Standard-Http-Headers|Standard HTTP Headers]]
