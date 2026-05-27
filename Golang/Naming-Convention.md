# Golang Naming Convention

Based on Effective Go, Go Code Review Comments, and Google Go Style Guide.

---

## Summary Table

| Identifier | Style | Example |
|-----------|-------|---------|
| Package | `lowercase`, single word | `order`, `httputil` |
| Exported identifier | `UpperCamelCase` | `OrderService`, `FindByID` |
| Unexported identifier | `lowerCamelCase` | `orderRepo`, `parseToken` |
| Constant | `UpperCamelCase` (exported) / `lowerCamelCase` (unexported) | `MaxRetryCount`, `defaultTimeout` |
| Interface | `UpperCamelCase` + `-er` suffix (1-method) | `Reader`, `Stringer`, `OrderSaver` |
| Error variable | `ErrXxx` | `ErrNotFound`, `ErrUnauthorized` |
| Error type | `XxxError` | `ValidationError`, `NotFoundError` |

---

## Packages

- Lowercase, single word. No underscores, no mixed case.
- Name after what the package **provides**, not what it contains.
- Avoid generic names: `util`, `common`, `misc`, `helper` — if you must, qualify them: `httputil`, `timeutil`.
- Do not stutter: if the package is `order`, the exported type is `Service`, not `OrderService` (callers write `order.Service`).

```go
// Good
package order
package httputil
package postgres

// Bad
package orderService
package utils
package Order
```

---

## Files

- Lowercase with underscores: `order_service.go`, `order_repository.go`.
- Test files: `order_service_test.go`.
- Group by purpose, not by type — don't create `types.go`, `interfaces.go` for a whole package.

---

## Variables & Parameters

- `lowerCamelCase`.
- Short names are fine in small scopes; prefer longer names as scope grows.
- Accepted short names: `i`, `j`, `k` (loops), `err` (errors), `ctx` (context), `wg` (WaitGroup), `mu` (Mutex).
- Abbreviations: keep common ones lowercase (`url`, `id`, `db`, `tx`); capitalize acronyms within exported names (`UserID`, `HTTPClient`, `parseURL`).

```go
// Acronym casing rules (exported)
userID := ...         // not userId
httpClient := ...     // unexported
HTTPClient            // exported type
parseURL()            // unexported func
ParseURL()            // exported func
```

---

## Constants

- Exported: `UpperCamelCase` (NOT `UPPER_SNAKE_CASE` — Go convention differs from Java/C).
- Unexported: `lowerCamelCase`.

```go
const (
    MaxRetryCount  = 3
    DefaultTimeout = 30 * time.Second
    defaultBufSize = 4096  // unexported
)
```

---

## Functions & Methods

- `UpperCamelCase` for exported, `lowerCamelCase` for unexported.
- Use verb phrases.
- Receiver names: short (1–2 letters), consistent within the type. Do not use `self` or `this`.

```go
// Good receiver names
func (o *Order) Cancel() error { ... }
func (s *orderService) findByID(id string) (*Order, error) { ... }

// Bad
func (self *Order) Cancel() error { ... }
func (orderService *orderService) FindByID(id string) (*Order, error) { ... }
```

---

## Interfaces

- Single-method interfaces: name = method name + `-er`.
- Multi-method interfaces: use a descriptive noun.
- Keep interfaces small — prefer 1–3 methods.

```go
type Reader interface {
    Read(p []byte) (n int, err error)
}

type OrderRepository interface {
    FindByID(ctx context.Context, id string) (*Order, error)
    Save(ctx context.Context, order *Order) error
}
```

---

## Errors

- Sentinel error values: `ErrXxx` (exported), `errXxx` (unexported).
- Custom error types: `XxxError`.
- Error messages: lowercase, no trailing punctuation, no "error:" prefix.

```go
var (
    ErrNotFound     = errors.New("not found")
    ErrUnauthorized = errors.New("unauthorized")
)

type ValidationError struct {
    Field   string
    Message string
}

func (e *ValidationError) Error() string {
    return fmt.Sprintf("validation error: %s — %s", e.Field, e.Message)
}
```

---

## Struct Fields

- Exported fields: `UpperCamelCase`.
- Unexported fields: `lowerCamelCase`.
- Embed types without field names (anonymous embedding) when adding behavior, not data.

```go
type Order struct {
    ID         string
    CustomerID string
    Items      []OrderItem
    Status     OrderStatus
    CreatedAt  time.Time
    total      money.Money // unexported computed field
}
```

---

## Boolean Names

- Must read as a yes/no question.

```go
// Good
isActive    bool
hasError    bool
canRetry    bool
enabled     bool   // acceptable for config fields

// Bad
active      bool   // ambiguous
error       bool   // reserved word anyway
```

---

## Context Parameter

- Always the **first** parameter, named `ctx`.

```go
func (s *orderService) FindByID(ctx context.Context, id string) (*Order, error)
```

---

## Test Names

- `Test<FunctionName>_<Scenario>` or `Test<FunctionName>/<subtest>`.
- Use `t.Run` for table-driven sub-tests.

```go
func TestPlaceOrder_ShouldSucceedWhenInputIsValid(t *testing.T) { ... }

func TestPlaceOrder(t *testing.T) {
    t.Run("succeeds with valid input", func(t *testing.T) { ... })
    t.Run("returns error when stock is zero", func(t *testing.T) { ... })
}
```

---

## What to Avoid

| Anti-Pattern | Why |
|---|---|
| `UPPER_SNAKE_CASE` constants | Not idiomatic Go |
| `GetXxx` for simple accessors | Just `Xxx()` — `Get` prefix is Java-ism |
| `IXxx` interface prefix | Not idiomatic Go |
| `self` / `this` receivers | Not idiomatic Go |
| Stutter (`order.OrderService`) | Redundant — callers already prefix with package |

---

## Related
- [[Clean-Architecture-Repo-Structure|Clean Architecture Repo Structure]]
