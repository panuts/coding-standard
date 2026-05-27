# Testing Standard

---

## Test Pyramid

```
        /\
       /E2E\          Few — slow, brittle, expensive
      /------\
     / Integr \       Some — verify real I/O boundaries
    /----------\
   /    Unit    \     Many — fast, isolated, cheap
  /--------------\
```

| Layer | Scope | Speed | Isolation |
|-------|-------|-------|-----------|
| **Unit** | Single class/function | < 10ms | Full mocks/stubs |
| **Integration** | Service + real DB/queue | < 500ms | Dockerized deps |
| **E2E / Contract** | Full system or API contract | Seconds | Staging/test env |

---

## Coverage Expectations

| Layer | Minimum Coverage |
|-------|-----------------|
| Domain / Business Logic | 90% |
| Use Case / Application | 80% |
| Adapter / Infrastructure | 60% (integration tests carry this) |
| Overall | 75% |

Coverage is a **floor**, not a goal. 100% coverage with trivial tests is worthless.

---

## Test Naming

Name tests so the failure message reads like a spec:

```
<unit>_should<result>_when<condition>

# Examples
OrderService_shouldReturnDiscount_whenUserIsPremium
PlaceOrder_shouldThrowNotFound_whenProductDoesNotExist
calculateTotal_shouldIncludeTax_whenRegionIsEU
```

For table-driven / parameterized tests, use descriptive case names:
```
"returns 0 when cart is empty"
"applies 10% discount when user has premium tier"
```

---

## Unit Tests

- Test **one behavior** per test — not one method.
- Arrange / Act / Assert (AAA) structure.
- Use mocks/stubs only for external dependencies (DB, HTTP, time, random).
- No `Thread.sleep`, no file I/O, no network calls.
- Each test must be **independent** — no shared mutable state between tests.

```java
// Good — tests one behavior
@Test
void shouldApplyDiscountWhenUserIsPremium() {
    // Arrange
    var user = User.premium("user-1");
    var cart = Cart.withItems(item("book", 100));
    var service = new PricingService();

    // Act
    var total = service.calculateTotal(cart, user);

    // Assert
    assertThat(total.getAmount()).isEqualByComparingTo("90.00");
}
```

---

## Integration Tests

- Use a **real database** (Testcontainers or embedded) — no in-memory substitutes for SQL tests.
- Use real message brokers for messaging tests.
- Reset state between tests (transactions rolled back, or truncate tables).
- Tag or separate integration tests so they can be skipped in fast feedback loops.

```java
@SpringBootTest
@Testcontainers
class OrderRepositoryIT {
    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:16");
}
```

---

## Contract Tests

- For service-to-service APIs, use **consumer-driven contract tests** (Pact).
- Provider must verify all consumer contracts in CI before merging.
- Contracts live in a Pact Broker or committed alongside the consumer.

---

## Test Data

- Use builder patterns or factory methods to create test data — never copy-paste large object literals.
- Keep test data minimal: set only the fields the test cares about.
- Never share test data files between unrelated tests.
- Use realistic but fake data — never use production data in tests.

---

## What Not to Test

- Framework internals (Spring wiring, ORM mappings — integration tests cover this).
- Trivial getters/setters with no logic.
- Third-party library behavior.
- Configuration values — test that they are loaded, not their specific content.

---

## Test Doubles Hierarchy

Prefer the simplest double that does the job:

```
Stub → Fake → Spy → Mock
```

| Double | Use When |
|--------|----------|
| **Stub** | Returns a fixed value; you don't care how it's called |
| **Fake** | Lightweight working implementation (in-memory repo) |
| **Spy** | Wraps a real object; records calls for assertions |
| **Mock** | Full behavior control + call verification |

Avoid over-mocking — if you mock everything, you're only testing the test.

---

## CI Requirements

All pull requests must pass:
1. All unit tests
2. All integration tests
3. Coverage gate (fail if below threshold)
4. No skipped/disabled tests added without a linked ticket

---

## Related
- [[Git-Workflow|Git Workflow]]
- [[../Java/Testing|Java Testing]]
- [[../Golang/Testing|Golang Testing]]
