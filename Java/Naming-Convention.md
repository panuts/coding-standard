# Java Naming Convention

Based on Google Java Style Guide and Oracle Code Conventions.

---

## Summary Table

| Identifier | Style | Example |
|-----------|-------|---------|
| Package | `lowercase.dots` | `com.example.orderservice` |
| Class / Interface / Enum | `UpperCamelCase` | `OrderService`, `PaymentGateway` |
| Method | `lowerCamelCase` | `calculateTotal()`, `findById()` |
| Variable | `lowerCamelCase` | `orderTotal`, `userId` |
| Constant | `UPPER_SNAKE_CASE` | `MAX_RETRY_COUNT`, `DEFAULT_TIMEOUT` |
| Type Parameter | Single capital letter or `UpperCamelCase` + `T` | `T`, `E`, `K`, `V`, `RequestT` |
| Annotation | `UpperCamelCase` | `@NotNull`, `@Service` |

---

## Packages

- All lowercase, no underscores.
- Use reverse domain + project + module: `com.example.projectname.modulename`.
- Keep segments short and meaningful.

```java
// Good
package com.example.orderservice.domain;

// Bad
package com.example.Order_Service.Domain;
```

---

## Classes

- `UpperCamelCase` (PascalCase).
- Use nouns or noun phrases.
- Suffix by role where appropriate.

| Suffix | Role |
|--------|------|
| `Service` | Business logic |
| `Repository` / `Dao` | Data access |
| `Controller` | HTTP layer |
| `Handler` | Event / message handler |
| `Mapper` | Object-to-object mapping |
| `Dto` | Data Transfer Object |
| `Entity` | JPA/ORM entity |
| `Config` | Configuration class |
| `Exception` | Custom exception |
| `Util` / `Helper` | Stateless utilities (use sparingly) |

```java
public class OrderService { ... }
public interface PaymentGateway { ... }
public class OrderNotFoundException extends RuntimeException { ... }
```

---

## Interfaces

- Do **not** prefix with `I` (avoid `IOrderService`).
- Name after capability or role: `Readable`, `PaymentGateway`, `UserRepository`.

---

## Methods

- `lowerCamelCase`, verb or verb phrase.
- Boolean methods: prefix with `is`, `has`, `can`, `should`.

```java
// Good
calculateTotalPrice()
findOrderById(long id)
isEligibleForDiscount()
hasActiveSubscription()

// Bad
CalcTotal()
order_find_by_id()
```

---

## Variables

- `lowerCamelCase`.
- Be descriptive; avoid single letters except loop indices (`i`, `j`, `k`) or lambda params.
- Avoid abbreviations unless universally understood (`url`, `id`, `dto`).

```java
int maxRetryCount = 3;
String userId;
List<Order> pendingOrders;

// Bad
int n = 3;
String u;
```

---

## Constants

- `static final` fields: `UPPER_SNAKE_CASE`.

```java
public static final int MAX_RETRY_COUNT = 3;
public static final String DEFAULT_ENCODING = "UTF-8";
public static final Duration SESSION_TIMEOUT = Duration.ofMinutes(30);
```

---

## Enums

- Enum type: `UpperCamelCase`.
- Enum constants: `UPPER_SNAKE_CASE`.

```java
public enum OrderStatus {
    PENDING,
    CONFIRMED,
    SHIPPED,
    DELIVERED,
    CANCELLED
}
```

---

## Type Parameters

| Convention | Usage |
|-----------|-------|
| `T` | General type |
| `E` | Element (collections) |
| `K`, `V` | Key, Value (maps) |
| `N` | Number |
| `R` | Return type |
| `RequestT`, `ResponseT` | Descriptive when more context needed |

---

## Test Classes & Methods

- Test class: `<ClassUnderTest>Test` or `<ClassUnderTest>IT` (integration test).
- Test method: describe the scenario clearly — `should<Result>When<Condition>`.

```java
class OrderServiceTest {
    @Test
    void shouldThrowNotFoundExceptionWhenOrderDoesNotExist() { ... }

    @Test
    void shouldReturnDiscountedPriceWhenUserIsPremium() { ... }
}
```

---

## Booleans

- Field/variable names must read as a yes/no question.

```java
// Good
boolean isActive;
boolean hasPermission;
boolean canRetry;

// Bad
boolean active;       // ambiguous
boolean permission;   // ambiguous
```

---

## File Names

- One top-level public class per file; file name = class name + `.java`.
- No spaces or special characters in file names.

---

## What to Avoid

- Hungarian notation (`strName`, `intCount`) — don't.
- Trailing underscores (`name_`) — don't.
- Single underscore as identifier (`_`) — reserved in Java 9+.
- Abbreviations that obscure meaning (`calcOrdTotForCust()`).
- Generic names: `Manager`, `Processor`, `Data`, `Info` without qualification.

---

## Related
- [[Clean-Architecture-Repo-Structure|Clean Architecture Repo Structure]]
