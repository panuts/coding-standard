# Java Exception Handling

---

## Checked vs. Unchecked

| Type | When to Use |
|------|-------------|
| **Unchecked** (`RuntimeException`) | Programming errors, business rule violations, most application exceptions |
| **Checked** (`Exception`) | Recoverable I/O conditions where the caller **must** handle the failure (rare) |

**Prefer unchecked exceptions** in application code. Checked exceptions leak implementation details through every layer.

```java
// Prefer unchecked
public class OrderNotFoundException extends RuntimeException {
    public OrderNotFoundException(String orderId) {
        super("Order not found: " + orderId);
    }
}

// Avoid checked exceptions in domain/application layers
// public Order findById(String id) throws OrderNotFoundException { ... }  // No
public Order findById(String id) {  // throws RuntimeException implicitly
    ...
}
```

---

## Custom Exception Hierarchy

Define a base exception per module; extend from it for specific cases.

```java
// Base
public abstract class ApplicationException extends RuntimeException {
    private final String errorCode;

    protected ApplicationException(String errorCode, String message) {
        super(message);
        this.errorCode = errorCode;
    }

    protected ApplicationException(String errorCode, String message, Throwable cause) {
        super(message, cause);
        this.errorCode = errorCode;
    }

    public String getErrorCode() { return errorCode; }
}

// Domain exceptions
public class OrderNotFoundException extends ApplicationException {
    public OrderNotFoundException(String orderId) {
        super("ORDER_NOT_FOUND", "Order not found: " + orderId);
    }
}

public class InsufficientStockException extends ApplicationException {
    public InsufficientStockException(String productId, int requested, int available) {
        super("INSUFFICIENT_STOCK",
            "Product %s: requested %d, available %d".formatted(productId, requested, available));
    }
}

public class OrderAlreadyCancelledException extends ApplicationException {
    public OrderAlreadyCancelledException(String orderId) {
        super("ORDER_ALREADY_CANCELLED", "Order %s is already cancelled".formatted(orderId));
    }
}
```

---

## Where to Handle Exceptions

**Handle at the boundary** — not in every layer.

```
Controller (HTTP boundary) — catches all exceptions, maps to HTTP responses
    ↓
Use Case / Service — lets domain exceptions propagate
    ↓
Domain — throws domain exceptions
    ↓
Repository / Adapter — wraps infrastructure exceptions into domain exceptions
```

```java
// Repository adapter — wrap infrastructure exceptions
public class OrderPersistenceAdapter implements OrderRepository {
    @Override
    public Order findById(String id) {
        return jpaRepository.findByPublicId(id)
            .map(mapper::toDomain)
            .orElseThrow(() -> new OrderNotFoundException(id));
    }

    @Override
    public void save(Order order) {
        try {
            jpaRepository.save(mapper.toEntity(order));
        } catch (DataAccessException ex) {
            throw new RepositoryException("Failed to save order: " + order.getId(), ex);
        }
    }
}
```

---

## Global Exception Handler (Spring Boot)

```java
@RestControllerAdvice
@Slf4j
public class GlobalExceptionHandler {

    @ExceptionHandler(OrderNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleNotFound(OrderNotFoundException ex) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND)
            .body(ErrorResponse.of(ex.getErrorCode(), ex.getMessage()));
    }

    @ExceptionHandler(ApplicationException.class)
    public ResponseEntity<ErrorResponse> handleApplicationException(ApplicationException ex) {
        log.warn("Application exception: code={}, message={}", ex.getErrorCode(), ex.getMessage());
        return ResponseEntity.status(HttpStatus.UNPROCESSABLE_ENTITY)
            .body(ErrorResponse.of(ex.getErrorCode(), ex.getMessage()));
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErrorResponse> handleValidation(MethodArgumentNotValidException ex) {
        List<FieldError> fieldErrors = ex.getBindingResult().getFieldErrors().stream()
            .map(e -> new FieldError(e.getField(), e.getDefaultMessage()))
            .toList();
        return ResponseEntity.status(HttpStatus.BAD_REQUEST)
            .body(ErrorResponse.ofValidation("VALIDATION_ERROR", fieldErrors));
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleUnexpected(Exception ex) {
        log.error("Unexpected error", ex);
        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
            .body(ErrorResponse.of("INTERNAL_ERROR", "An unexpected error occurred."));
    }
}
```

---

## Exception to HTTP Status Mapping

| Exception Type | HTTP Status |
|---------------|-------------|
| `OrderNotFoundException`, `UserNotFoundException` | `404 Not Found` |
| `OrderAlreadyCancelledException`, `ConflictException` | `409 Conflict` |
| `InsufficientStockException`, business rule violation | `422 Unprocessable Entity` |
| `ValidationException`, bad input | `400 Bad Request` |
| `UnauthorizedException` | `401 Unauthorized` |
| `ForbiddenException` | `403 Forbidden` |
| `RepositoryException`, infrastructure failure | `500 Internal Server Error` |

---

## Rules

- **Never swallow exceptions silently.** `catch (Exception e) {}` is always wrong.
- **Never catch `Exception` or `Throwable`** in business logic — only at the boundary handler.
- **Always chain causes** when wrapping: `new RepositoryException("...", originalException)`.
- **Log at the handler**, not at the throw site. Log once, not at every layer.
- **Don't use exceptions for flow control** — don't throw/catch to branch normal logic.
- **Include context** in the message: which ID, what value, what operation failed.

```java
// Good — includes context
throw new OrderNotFoundException(orderId);

// Bad — no context
throw new OrderNotFoundException("not found");

// Bad — exception for flow control
try {
    return orderRepo.findById(id);
} catch (OrderNotFoundException e) {
    return createNewOrder();  // Use Optional instead
}
```

---

## Optional vs. Exception

Use `Optional<T>` when absence is a **normal, expected result**. Throw an exception when absence is **unexpected or exceptional**.

```java
// Normal — caller decides what to do with empty
Optional<Order> findByIdOptional(String id);

// Exceptional — order must exist by this point in the flow
Order findById(String id);  // throws OrderNotFoundException
```

---

## Related
- [[Naming-Convention|Java Naming Convention]]
- [[../Common/Standard-Http-Response|Standard HTTP Response — Error Codes]]
- [[Logging|Java Logging]]
