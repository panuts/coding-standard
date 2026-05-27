# Standard HTTP Headers

---

## Request Headers

### Authentication
| Header | Purpose | Example |
|--------|---------|---------|
| `Authorization` | Carries credentials | `Bearer eyJhbGci...` |
| `X-API-Key` | API key (non-standard but common) | `X-API-Key: abc123` |

### Content Negotiation
| Header | Purpose | Example |
|--------|---------|---------|
| `Content-Type` | Media type of the request body | `application/json; charset=utf-8` |
| `Accept` | Acceptable response media types | `application/json` |
| `Accept-Language` | Preferred response language | `en-US,en;q=0.9` |
| `Accept-Encoding` | Acceptable content encodings | `gzip, deflate, br` |

### Caching
| Header | Purpose | Example |
|--------|---------|---------|
| `If-None-Match` | Conditional GET using ETag | `"abc123"` |
| `If-Modified-Since` | Conditional GET using date | `Mon, 01 Jan 2024 00:00:00 GMT` |
| `Cache-Control` | Caching directives | `no-cache` |

### Tracing & Correlation
| Header | Purpose | Example |
|--------|---------|---------|
| `X-Request-ID` | Client-generated request identifier | `550e8400-e29b-41d4-a716-446655440000` |
| `X-Correlation-ID` | Trace across services | `550e8400-e29b-41d4-a716-446655440000` |
| `X-B3-TraceId` | Zipkin/B3 distributed tracing | `463ac35c9f6413ad48485a3953bb6124` |
| `traceparent` | W3C Trace Context (preferred) | `00-0af7651916cd43dd8448eb211c80319c-b7ad6b7169203331-01` |

### Forwarding
| Header | Purpose | Example |
|--------|---------|---------|
| `X-Forwarded-For` | Originating IP (set by proxy) | `203.0.113.195, 70.41.3.18` |
| `X-Forwarded-Proto` | Originating protocol | `https` |
| `X-Forwarded-Host` | Originating host | `api.example.com` |
| `Forwarded` | RFC 7239 standard replacement | `for=192.0.2.60;proto=http;by=203.0.113.43` |

### Idempotency
| Header | Purpose | Example |
|--------|---------|---------|
| `Idempotency-Key` | Deduplication key for POST/PATCH | `550e8400-e29b-41d4-a716-446655440000` |

---

## Response Headers

### Security Headers (Required for all APIs and web apps)

| Header | Recommended Value | Purpose |
|--------|-------------------|---------|
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains` | Force HTTPS for 1 year |
| `X-Content-Type-Options` | `nosniff` | Prevent MIME sniffing |
| `X-Frame-Options` | `DENY` | Prevent clickjacking |
| `Content-Security-Policy` | `default-src 'none'; frame-ancestors 'none'` | XSS mitigation |
| `Referrer-Policy` | `strict-origin-when-cross-origin` | Control referrer leakage |
| `Permissions-Policy` | `geolocation=(), camera=(), microphone=()` | Restrict browser features |
| `Cross-Origin-Opener-Policy` | `same-origin` | Isolate browsing context |
| `Cross-Origin-Resource-Policy` | `same-origin` | Restrict cross-origin reads |

### Caching
| Header | Purpose | Example |
|--------|---------|---------|
| `Cache-Control` | Caching directives | `no-store` (sensitive), `public, max-age=3600` (public) |
| `ETag` | Resource version fingerprint | `"abc123"` |
| `Last-Modified` | Last modification date | `Tue, 15 Nov 2024 08:12:31 GMT` |
| `Expires` | Deprecated — use Cache-Control instead | — |

### Content
| Header | Purpose | Example |
|--------|---------|---------|
| `Content-Type` | Media type of response body | `application/json; charset=utf-8` |
| `Content-Encoding` | Compression used | `gzip` |
| `Content-Language` | Language of response | `en-US` |
| `Content-Length` | Size in bytes | `1234` |

### Rate Limiting
| Header | Purpose | Example |
|--------|---------|---------|
| `X-RateLimit-Limit` | Max requests allowed in window | `1000` |
| `X-RateLimit-Remaining` | Remaining requests in window | `950` |
| `X-RateLimit-Reset` | Unix timestamp when window resets | `1703001600` |
| `Retry-After` | Seconds to wait (used with 429) | `60` |

### Pagination
| Header | Purpose | Example |
|--------|---------|---------|
| `X-Total-Count` | Total number of items | `243` |
| `Link` | RFC 5988 pagination links | `<https://api.example.com/items?page=2>; rel="next"` |

### Tracing
| Header | Purpose | Example |
|--------|---------|---------|
| `X-Request-ID` | Echo back the request ID | `550e8400-e29b-41d4-a716-446655440000` |
| `X-Response-Time` | Processing time in ms | `42` |

### Versioning
| Header | Purpose | Example |
|--------|---------|---------|
| `Deprecation` | RFC 8594 — marks deprecated endpoint | `true` or `Sun, 01 Jan 2028 00:00:00 GMT` |
| `Sunset` | Date the endpoint will be removed | `Sun, 01 Jan 2028 00:00:00 GMT` |
| `Link` | Points to successor endpoint | `<https://api.example.com/v2/resource>; rel="successor-version"` |

---

## Minimal Secure API Response Header Set

Every API response should include at minimum:

```http
Content-Type: application/json; charset=utf-8
Cache-Control: no-store
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Strict-Transport-Security: max-age=31536000; includeSubDomains
X-Request-ID: <echo-from-request-or-generated>
```

---

## Headers to Never Send

| Header | Reason |
|--------|--------|
| `Server` | Reveals server software/version |
| `X-Powered-By` | Reveals framework/runtime |
| `X-AspNet-Version` | Reveals .NET version |

Remove these in the web server or API gateway config.

---

## Related
- [[../Security/Secure-API|Secure API Design]]
- [[Standard-Http-Response|Standard HTTP Response]]
