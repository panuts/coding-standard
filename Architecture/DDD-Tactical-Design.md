# DDD Tactical Design

Tactical Design provides the **building blocks** for modeling a single Bounded Context in code.

---

## Building Blocks Overview

```
┌─────────────────────────────────────────────┐
│              Bounded Context                 │
│                                              │
│   ┌──────────────────────────────────┐       │
│   │         AGGREGATE                │       │
│   │  ┌─────────────────┐             │       │
│   │  │  Aggregate Root  │ (Entity)   │       │
│   │  │  ┌────────────┐  │             │       │
│   │  │  │   Entity   │  │             │       │
│   │  │  └────────────┘  │             │       │
│   │  │  ┌─────────────┐ │             │       │
│   │  │  │ Value Object│ │             │       │
│   │  │  └─────────────┘ │             │       │
│   │  └─────────────────┘             │       │
│   └──────────────────────────────────┘       │
│                                              │
│   Domain Events   Repository (interface)     │
│   Domain Service  Factory                    │
└─────────────────────────────────────────────┘
```

---

## Entity

An object defined by its **identity**, not its attributes. Two entities with the same ID are the same entity even if all other attributes differ.

```java
// Java
public class Order {
    private final String id;       // Identity
    private OrderStatus status;
    private List<OrderItem> items;
    private Money total;

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Order other)) return false;
        return id.equals(other.id);  // Equality based on ID only
    }

    @Override
    public int hashCode() { return id.hashCode(); }
}
```

```go
// Go
type Order struct {
    id     string  // identity
    status OrderStatus
    items  []OrderItem
    total  Money
}

func (a *Order) Equal(b *Order) bool {
    return a.id == b.id  // identity-based equality
}
```

---

## Value Object

An object defined by its **attributes** (value), not by identity. Immutable. Replaceable.

Two value objects with the same attributes are equal and interchangeable.

```java
// Java — immutable, no setters, equality by value
public final class Money {
    private final BigDecimal amount;
    private final Currency currency;

    public Money(BigDecimal amount, Currency currency) {
        if (amount.compareTo(BigDecimal.ZERO) < 0)
            throw new IllegalArgumentException("Amount cannot be negative");
        this.amount = amount;
        this.currency = currency;
    }

    public Money add(Money other) {
        if (!this.currency.equals(other.currency))
            throw new IllegalArgumentException("Cannot add different currencies");
        return new Money(this.amount.add(other.amount), this.currency);  // returns new instance
    }

    @Override
    public boolean equals(Object o) {
        if (!(o instanceof Money other)) return false;
        return amount.compareTo(other.amount) == 0 && currency.equals(other.currency);
    }
}
```

```go
// Go — immutable by convention (no pointer receiver mutations)
type Money struct {
    amount   decimal.Decimal
    currency Currency
}

func NewMoney(amount decimal.Decimal, currency Currency) (Money, error) {
    if amount.IsNegative() {
        return Money{}, errors.New("amount cannot be negative")
    }
    return Money{amount: amount, currency: currency}, nil
}

func (m Money) Add(other Money) (Money, error) {
    if m.currency != other.currency {
        return Money{}, errors.New("currency mismatch")
    }
    return Money{amount: m.amount.Add(other.amount), currency: m.currency}, nil
}
```

### Good Value Object Candidates
- `Money { amount, currency }`
- `Address { street, city, country, postalCode }`
- `Email { value }` — self-validating
- `DateRange { start, end }` — with invariant start ≤ end
- `Quantity { value, unit }`
- `OrderStatus` (enum as value object)

---

## Aggregate

A cluster of entities and value objects that form a **consistency boundary**. All changes to the aggregate go through the **Aggregate Root**.

### Rules
1. External objects reference the aggregate only via the **Aggregate Root** — never directly to internal entities.
2. All invariants (business rules) are enforced within the aggregate.
3. Only one aggregate is modified per transaction (keep aggregates small).
4. Reference other aggregates by **ID only** (not by object reference).

```java
// Aggregate Root
public class Order {
    private final String id;
    private OrderStatus status;
    private final List<OrderItem> items = new ArrayList<>();  // Internal entity
    private Money total;

    // All modifications go through the root
    public void addItem(String productId, int quantity, Money unitPrice) {
        if (status != OrderStatus.DRAFT)
            throw new OrderNotEditableException(id);
        items.add(new OrderItem(productId, quantity, unitPrice));
        recalculateTotal();
    }

    public void place() {
        if (items.isEmpty())
            throw new EmptyOrderException(id);
        this.status = OrderStatus.PENDING;
        registerEvent(new OrderPlacedEvent(id, customerId, total));
    }

    public void cancel() {
        if (status == OrderStatus.SHIPPED || status == OrderStatus.DELIVERED)
            throw new OrderNotCancellableException(id);
        this.status = OrderStatus.CANCELLED;
        registerEvent(new OrderCancelledEvent(id));
    }

    // Invariant enforced internally
    private void recalculateTotal() {
        this.total = items.stream()
            .map(OrderItem::subtotal)
            .reduce(Money.ZERO, Money::add);
    }
}

// Internal entity — not accessible from outside the aggregate
class OrderItem {
    private final String productId;
    private final int quantity;
    private final Money unitPrice;

    Money subtotal() {
        return unitPrice.multiply(quantity);
    }
}
```

### Aggregate Design Guidelines
- **Small aggregates** — prefer many small aggregates over one large one.
- An aggregate that spans multiple database rows is a sign it's too large.
- If you need to update two aggregates in one transaction, you probably need a domain event + eventual consistency instead.

---

## Domain Event

A record of **something that happened** in the domain. Immutable, past tense.

```java
// Java
public record OrderPlacedEvent(
    String orderId,
    String customerId,
    Money total,
    Instant occurredAt
) implements DomainEvent {

    public OrderPlacedEvent(String orderId, String customerId, Money total) {
        this(orderId, customerId, total, Instant.now());
    }
}
```

```go
// Go
type OrderPlacedEvent struct {
    OrderID    string
    CustomerID string
    Total      Money
    OccurredAt time.Time
}

func (e OrderPlacedEvent) EventName() string { return "order.placed" }
```

### Publishing Domain Events

Aggregates collect events internally; the application layer publishes them after persisting.

```java
// Application service — persist then publish
@Transactional
public OrderResult placeOrder(PlaceOrderCommand cmd) {
    Order order = Order.create(cmd.customerId(), cmd.items());
    order.place();
    orderRepository.save(order);
    eventPublisher.publishAll(order.pullEvents());  // publish after commit
    return OrderResult.from(order);
}

// Aggregate — collects events
public class Order {
    private final List<DomainEvent> events = new ArrayList<>();

    protected void registerEvent(DomainEvent event) {
        events.add(event);
    }

    public List<DomainEvent> pullEvents() {
        var pending = List.copyOf(events);
        events.clear();
        return pending;
    }
}
```

---

## Repository

An interface in the **domain layer** that abstracts data access. Returns domain objects, not DTOs or ORM entities.

```java
// Domain layer — interface only, no framework imports
public interface OrderRepository {
    Optional<Order> findById(String id);
    List<Order> findByCustomerId(String customerId);
    void save(Order order);
    void delete(String id);
}
```

```go
// Domain layer
type OrderRepository interface {
    FindByID(ctx context.Context, id string) (*Order, error)
    FindByCustomerID(ctx context.Context, customerID string) ([]*Order, error)
    Save(ctx context.Context, order *Order) error
    Delete(ctx context.Context, id string) error
}
```

**Implementation** lives in the infrastructure/adapter layer (JPA, SQL, MongoDB).

### Repository vs. DAO

| Repository | DAO (Data Access Object) |
|-----------|--------------------------|
| Returns domain objects | Returns database rows / DTOs |
| Part of the domain model | Technical pattern |
| Collection-like interface | CRUD-oriented |
| Hides persistence technology | May expose persistence details |

Use Repositories in DDD — DAOs are a lower-level pattern.

---

## Domain Service

Business logic that:
- Doesn't naturally belong to a single Entity or Value Object.
- Operates on multiple aggregates.
- Represents a domain concept (not just a utility).

```java
// Domain service — stateless, pure domain logic
public class TransferService {
    public void transfer(Account source, Account destination, Money amount) {
        if (!source.canWithdraw(amount))
            throw new InsufficientFundsException(source.getId());
        source.debit(amount);
        destination.credit(amount);
    }
}
```

```go
type TransferService struct{}

func (s TransferService) Transfer(source, destination *Account, amount Money) error {
    if !source.CanWithdraw(amount) {
        return &InsufficientFundsError{AccountID: source.ID()}
    }
    source.Debit(amount)
    destination.Credit(amount)
    return nil
}
```

**Signs you need a Domain Service:**
- You have logic that doesn't fit on any one aggregate.
- Logic involves multiple aggregates.
- The operation is meaningful in the Ubiquitous Language as a verb/process.

---

## Factory

Encapsulates complex creation logic for aggregates or value objects.

```java
public class OrderFactory {
    public Order createFromCart(Cart cart, Customer customer) {
        validateCart(cart);
        List<OrderItem> items = cart.getItems().stream()
            .map(cartItem -> new OrderItem(
                cartItem.getProductId(),
                cartItem.getQuantity(),
                cartItem.getUnitPrice()
            ))
            .toList();
        return new Order(idGenerator.generate(), customer.getId(), items);
    }
}
```

Use a Factory when:
- Construction logic is complex or involves multiple steps.
- The aggregate root's constructor would become too complex.
- You need to enforce invariants during construction.

---

## Application Service

Orchestrates use cases. Lives in the **application layer**, not the domain.

Responsibilities:
- Load aggregates from repositories.
- Call domain methods.
- Persist changes.
- Publish domain events.
- Translate to/from DTOs.

```java
@Service
@Transactional
public class PlaceOrderApplicationService {

    private final OrderRepository orderRepository;
    private final CustomerRepository customerRepository;
    private final DomainEventPublisher eventPublisher;

    public OrderDto placeOrder(PlaceOrderCommand command) {
        // Load
        Customer customer = customerRepository.findById(command.customerId())
            .orElseThrow(() -> new CustomerNotFoundException(command.customerId()));

        // Domain logic
        Order order = Order.create(customer.getId(), mapItems(command.items()));
        order.place();

        // Persist
        orderRepository.save(order);

        // Publish events
        eventPublisher.publishAll(order.pullEvents());

        // Return DTO (not domain object)
        return OrderDto.from(order);
    }
}
```

---

## Specification Pattern (Optional)

Encapsulates a business rule as a reusable, composable object.

```java
public interface Specification<T> {
    boolean isSatisfiedBy(T t);

    default Specification<T> and(Specification<T> other) {
        return t -> this.isSatisfiedBy(t) && other.isSatisfiedBy(t);
    }
}

public class EligibleForDiscountSpec implements Specification<Customer> {
    @Override
    public boolean isSatisfiedBy(Customer customer) {
        return customer.getTier() == CustomerTier.PREMIUM
            && customer.getOrderCount() >= 5;
    }
}

// Usage
var spec = new EligibleForDiscountSpec().and(new ActiveCustomerSpec());
if (spec.isSatisfiedBy(customer)) { ... }
```

---

## Mapping DDD to Clean Architecture

```
DDD Concept              Clean Architecture Layer
────────────────────────────────────────────────
Entity                   domain/
Value Object             domain/
Aggregate Root           domain/
Domain Event             domain/
Repository (interface)   domain/ or application/port/out/
Domain Service           domain/
Factory                  domain/
Application Service      application/
DTO / Command / Query    application/
Repository (impl)        adapter/persistence/ or infrastructure/
```

---

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Anemic Domain Model — entities are just bags of getters/setters, logic lives in services | Move logic into entities and value objects |
| Fat Application Service — contains business rules | Move rules into the domain layer |
| Sharing aggregates across bounded contexts | Share by ID only; use ACL for translation |
| One giant aggregate | Break into multiple small aggregates connected by ID |
| Using ORM entities as domain entities | Keep them separate; map between them in the adapter |

---

## Related
- [[DDD-Strategic-Design|DDD Strategic Design]]
- [[Microservice-Architecture|Microservice Architecture]]
- [[../Java/Clean-Architecture-Repo-Structure|Java Clean Architecture]]
- [[../Golang/Clean-Architecture-Repo-Structure|Golang Clean Architecture]]
