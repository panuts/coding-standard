# Code Anti-Patterns

General programming anti-patterns that appear in any language. Each entry lists the symptom, the problem, and the fix.

---

## God Object / God Class

**Symptom:** One class that knows everything and does everything. Hundreds of methods, thousands of lines.

**Problem:** Impossible to test in isolation. Every change risks breaking unrelated behaviour. Becomes a merge conflict magnet.

**Fix:** Apply the Single Responsibility Principle. Extract cohesive groups of behaviour into separate classes. Look for natural seams — clusters of fields that are always used together are a new class waiting to emerge.

```java
// Bad
public class OrderManager {
    public void placeOrder() { ... }
    public void sendEmail() { ... }
    public void calculateTax() { ... }
    public void generateInvoicePdf() { ... }
    public void updateInventory() { ... }
    public BigDecimal convertCurrency() { ... }
    // 200 more methods...
}

// Good — each class has one reason to change
public class OrderService { ... }
public class NotificationService { ... }
public class TaxCalculator { ... }
public class InvoiceGenerator { ... }
```

---

## Spaghetti Code

**Symptom:** Control flow jumps around unpredictably. Deep nesting, long chains of conditions, no clear structure.

**Problem:** Unreadable, untestable, fragile. Every change requires reading the entire function to understand impact.

**Fix:** Early returns / guard clauses to reduce nesting. Extract functions with descriptive names. Keep cyclomatic complexity ≤ 10.

```java
// Bad — 4 levels of nesting
public void processOrder(Order order) {
    if (order != null) {
        if (order.isValid()) {
            if (order.getCustomer() != null) {
                if (order.getCustomer().isActive()) {
                    doProcess(order);
                }
            }
        }
    }
}

// Good — guard clauses
public void processOrder(Order order) {
    if (order == null) return;
    if (!order.isValid()) return;
    if (order.getCustomer() == null) return;
    if (!order.getCustomer().isActive()) return;
    doProcess(order);
}
```

---

## Copy-Paste Programming (WET)

**Symptom:** The same logic copy-pasted across multiple places with minor variations.

**Problem:** Bug fixes and changes must be applied in every copy. One will always be missed.

**Fix:** Extract the common logic into a function, method, or class. Apply the DRY (Don't Repeat Yourself) principle. Rule of three: the third time you write the same thing, extract it.

---

## Magic Numbers and Magic Strings

**Symptom:** Literal values scattered through the code with no explanation.

**Problem:** A reader has no idea what `86400`, `3`, or `"ACTIVE"` mean without reading surrounding code carefully.

**Fix:** Replace with named constants whose names explain the intent.

```java
// Bad
if (user.getAge() >= 18 && session.getDurationSeconds() > 86400) {
    status = "ACTIVE";
}

// Good
private static final int LEGAL_AGE = 18;
private static final int SESSION_EXPIRY_SECONDS = 86400;
private static final String STATUS_ACTIVE = "ACTIVE";

if (user.getAge() >= LEGAL_AGE && session.getDurationSeconds() > SESSION_EXPIRY_SECONDS) {
    status = STATUS_ACTIVE;
}
```

---

## Primitive Obsession

**Symptom:** Using raw primitives (`String`, `int`, `boolean`) for domain concepts that have their own rules.

**Problem:** Validation is scattered everywhere. No type safety. An `orderId: String` and a `customerId: String` can be accidentally swapped.

**Fix:** Wrap domain concepts in Value Objects.

```java
// Bad
public void placeOrder(String customerId, String productId, int quantity) { ... }

// Good — type-safe, self-validating
public void placeOrder(CustomerId customerId, ProductId productId, Quantity quantity) { ... }

public record Email(String value) {
    public Email {
        if (!value.contains("@")) throw new IllegalArgumentException("Invalid email: " + value);
    }
}
```

---

## Feature Envy

**Symptom:** A method in class A spends most of its time accessing data from class B.

**Problem:** The method belongs in class B, not A. It creates coupling and defeats encapsulation.

**Fix:** Move the method to the class whose data it uses most.

```java
// Bad — OrderPrinter knows too much about Order internals
public class OrderPrinter {
    public String format(Order order) {
        return order.getCustomer().getName() + " ordered " +
               order.getItems().size() + " items totaling " +
               order.getItems().stream().mapToDouble(i -> i.getPrice() * i.getQty()).sum();
    }
}

// Good — Order knows how to describe itself
public class Order {
    public String toSummary() {
        return customer.getName() + " ordered " + items.size() + " items totaling " + total;
    }
}
```

---

## Long Parameter List

**Symptom:** Methods with 5+ parameters.

**Problem:** Hard to read call sites. Easy to pass arguments in the wrong order. Hard to add new optional params.

**Fix:** Introduce a Parameter Object or Command/Request object.

```java
// Bad
public Order createOrder(String customerId, String productId, int quantity,
                          String couponCode, String shippingAddress, boolean isPriority) { ... }

// Good
public Order createOrder(PlaceOrderCommand command) { ... }

public record PlaceOrderCommand(
    String customerId,
    String productId,
    int quantity,
    String couponCode,
    String shippingAddress,
    boolean isPriority
) {}
```

---

## Dead Code

**Symptom:** Commented-out code, methods that are never called, variables that are assigned but never read.

**Problem:** Confuses readers. They wonder "was this intentional? Is this needed for something?" Adds maintenance burden.

**Fix:** Delete it. Git history preserves it if it's ever needed again. Comments like `// might need this later` are a code smell.

---

## Shotgun Surgery

**Symptom:** A single logical change requires modifying many unrelated classes.

**Problem:** High coupling. Risk of missing one of the scattered changes.

**Fix:** Consolidate the related logic into one place. Apply the cohesion principle — things that change together should live together.

---

## Divergent Change

**Symptom:** One class changes frequently for many different unrelated reasons.

**Problem:** The class has multiple responsibilities (related to God Object). Each change risks breaking another concern.

**Fix:** Split the class into separate classes, each with a single reason to change.

---

## Speculative Generality

**Symptom:** Abstract base classes, hooks, and extension points added "just in case we need it later." Interfaces with only one implementation. Parameters that are never used.

**Problem:** Wasted complexity. YAGNI — You Aren't Gonna Need It. The abstraction usually ends up being the wrong one when the real need arrives.

**Fix:** Write the simplest code that solves today's problem. Refactor when the second use case actually arrives.

---

## Boolean Trap / Flag Parameter

**Symptom:** A `boolean` parameter that changes the behaviour of a method in a non-obvious way.

**Problem:** Call sites are unreadable. `sendEmail(user, true)` — what does `true` mean?

**Fix:** Replace with two methods, or use an enum.

```java
// Bad
createUser(details, true);   // what does true mean?
createUser(details, false);  // and false?

// Good — self-documenting
createUser(details);
createAdminUser(details);

// Or with enum
createUser(details, UserRole.ADMIN);
createUser(details, UserRole.STANDARD);
```

---

## Null Overloading

**Symptom:** `null` used to mean multiple different things: "not found", "not applicable", "not yet loaded", "disabled".

**Problem:** Callers must guess which null case they are handling. `NullPointerException` risk.

**Fix:** Use `Optional<T>` for "might not exist". Use sentinel objects, empty collections, or separate booleans for other cases. Prefer explicit types over null for domain concepts.

---

## Inappropriate Intimacy

**Symptom:** Two classes access each other's private internals heavily — bidirectional dependencies.

**Problem:** Tight coupling. Classes cannot be changed or tested independently.

**Fix:** Move shared behaviour to a third class. Introduce a clear interface boundary. Reduce bidirectional dependencies to unidirectional.

---

## Related
- [[Architecture-Anti-Patterns|Architecture Anti-Patterns]]
- [[API-Anti-Patterns|API Anti-Patterns]]
- [[DDD-Anti-Patterns|DDD Anti-Patterns]]
- [[../Architecture/DDD-Tactical-Design|DDD Tactical Design]]
