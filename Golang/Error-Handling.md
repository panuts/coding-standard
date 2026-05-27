# Golang Error Handling

---

## Core Philosophy

- Errors are values — handle them explicitly, not via exceptions.
- Return `error` as the last return value.
- Never ignore an error — use `_` only when you have a deliberate reason (document it).

---

## Returning Errors

```go
// Correct — error is last return value
func (s *orderService) FindByID(ctx context.Context, id string) (*Order, error) {
    order, err := s.repo.FindByID(ctx, id)
    if err != nil {
        return nil, fmt.Errorf("orderService.FindByID: %w", err)
    }
    return order, nil
}

// Wrong — error is not last
func FindByID(id string) (error, *Order) { ... }
```

---

## Error Wrapping (`%w`)

Always wrap errors with context when returning up the call stack.

```go
// Wrap with context
if err := db.QueryRow(ctx, query, id).Scan(&order); err != nil {
    return nil, fmt.Errorf("findOrderByID id=%s: %w", id, err)
}
```

The `%w` verb wraps so callers can use `errors.Is` and `errors.As`.

```go
// Unwrap to check type
if errors.Is(err, ErrNotFound) { ... }

var validationErr *ValidationError
if errors.As(err, &validationErr) {
    // handle validation error
}
```

**Do not** use `fmt.Errorf("...: %v", err)` — `%v` does not wrap; callers cannot inspect the error type.

---

## Sentinel Errors

Define sentinel errors for known, recoverable conditions.

```go
// domain/errors.go
var (
    ErrNotFound      = errors.New("not found")
    ErrUnauthorized  = errors.New("unauthorized")
    ErrConflict      = errors.New("conflict")
    ErrInvalidInput  = errors.New("invalid input")
)
```

```go
// Usage — wrap sentinel with context
if order == nil {
    return nil, fmt.Errorf("order id=%s: %w", id, ErrNotFound)
}

// Check at the handler
if errors.Is(err, ErrNotFound) {
    http.Error(w, "not found", http.StatusNotFound)
    return
}
```

---

## Custom Error Types

Use custom types when the handler needs structured data from the error.

```go
type ValidationError struct {
    Field   string
    Message string
}

func (e *ValidationError) Error() string {
    return fmt.Sprintf("validation error: %s — %s", e.Field, e.Message)
}

// Return it
return nil, &ValidationError{Field: "email", Message: "must be a valid email"}

// Handle it
var ve *ValidationError
if errors.As(err, &ve) {
    writeJSON(w, http.StatusBadRequest, errorResponse{
        Code:    "VALIDATION_ERROR",
        Message: ve.Message,
        Field:   ve.Field,
    })
    return
}
```

---

## Error Handling in HTTP Handlers

Centralize HTTP error mapping to avoid repetition.

```go
// adapter/http/errors.go
func handleError(w http.ResponseWriter, err error) {
    switch {
    case errors.Is(err, domain.ErrNotFound):
        writeError(w, http.StatusNotFound, "NOT_FOUND", "resource not found")
    case errors.Is(err, domain.ErrUnauthorized):
        writeError(w, http.StatusUnauthorized, "UNAUTHORIZED", "authentication required")
    case errors.Is(err, domain.ErrConflict):
        writeError(w, http.StatusConflict, "CONFLICT", err.Error())

    default:
        var ve *domain.ValidationError
        if errors.As(err, &ve) {
            writeError(w, http.StatusBadRequest, "VALIDATION_ERROR", ve.Error())
            return
        }
        // Unexpected error — log full detail, return generic message
        slog.Error("unexpected error", "err", err)
        writeError(w, http.StatusInternalServerError, "INTERNAL_ERROR", "an unexpected error occurred")
    }
}
```

---

## Panic vs. Error

- Use `error` for all expected failure paths.
- Use `panic` only for **programmer errors** (nil pointer in a function that documents a non-nil precondition, unrecoverable state).
- **Never** use `panic` for user-facing or I/O errors.
- Recover from panics only at the top-level HTTP handler (to prevent crashes from taking down the whole process).

```go
// Middleware — recover from unexpected panics
func recoverMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        defer func() {
            if r := recover(); r != nil {
                slog.Error("panic recovered", "panic", r, "stack", debug.Stack())
                http.Error(w, "internal server error", http.StatusInternalServerError)
            }
        }()
        next.ServeHTTP(w, r)
    })
}
```

---

## Logging Errors

```go
// Log at the handler boundary — not at every return site
slog.Error("failed to place order",
    "err", err,
    "orderId", cmd.OrderID,
    "requestId", requestID(ctx),
)

// Use %v for logging (no wrapping needed — just displaying)
slog.Debug("cache miss", "key", key)
```

---

## Common Mistakes

```go
// Bad — ignores error
os.Remove(tmpFile)

// Bad — shadows outer err
if err := doA(); err != nil {
    if err := doB(); err != nil {  // shadows outer err — confusing
        return err
    }
}

// Bad — double-logs error at every layer
func (s *service) doThing() error {
    err := s.repo.query()
    if err != nil {
        log.Printf("repo error: %v", err)  // logged here
        return err                          // and again at caller
    }
}

// Good — wrap and return; log only at the handler
func (s *service) doThing() error {
    if err := s.repo.query(); err != nil {
        return fmt.Errorf("doThing: %w", err)
    }
    return nil
}
```

---

## Related
- [[Naming-Convention|Golang Naming Convention]]
- [[../Common/Logging-Standard|Logging Standard]]
- [[../Common/Standard-Http-Response|Standard HTTP Response — Error Codes]]
