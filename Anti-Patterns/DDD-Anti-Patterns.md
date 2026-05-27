# DDD Anti-Patterns

Common mistakes when applying Domain-Driven Design.

---

## Anemic Domain Model

**The most common DDD anti-pattern**, coined by Martin Fowler.

**Symptom:** Domain objects are plain data containers — getters and setters only, no behaviour. All business logic lives in `Service` or `Manager` classes.

```java
// Bad — anemic Order entity
public class Order {
    private String id;
    private OrderStatus status;
    private List<OrderItem> items;
    // Only getters and setters, zero business logic
    public void setStatus(OrderStatus status) { this.status = status; }
    public List<OrderItem> getItems() { return items; }
}

// Bad — business logic dumped into a service
public class OrderService {
    public void cancel(Order order) {
        if (order.getStatus() == OrderStatus.SHIPPED) {
            throw new RuntimeException("Cannot cancel shipped order");
        }
        order.setStatus(OrderStatus.CANCELLED);  // service manipulates state directly
    }
}
```

**Problem:** Domain rules are scattered across services. The same rule gets duplicated in multiple places. The model doesn't represent the domain — it's just a data bag.

**Fix:** Move behaviour and invariants into the entity. The entity owns its state transitions.

```java
// Good — rich domain entity
public class Order {
    private String id;
    private OrderStatus status;
    private List<OrderItem> items;

    public void cancel() {
        if (status == OrderStatus.SHIPPED)
            throw new OrderNotCancellableException(id);
        this.status = OrderStatus.CANCELLED;
        registerEvent(new OrderCancelledEvent(id));
    }

    public void addItem(OrderItem item) {
        if (status != OrderStatus.DRAFT)
            throw new OrderNotEditableException(id);
        items.add(item);
    }
}
```

---

## Fat Application Service

**Symptom:** Application services contain business logic, domain decisions, and complex orchestration beyond just coordinating use cases.

```java
// Bad — business rule buried in application service
public class PlaceOrderService {
    public void placeOrder(PlaceOrderCommand cmd) {
        // Business logic does NOT belong here
        if (cmd.getItems().isEmpty()) throw new RuntimeException("No items");
        BigDecimal total = cmd.getItems().stream()
            .map(i -> i.getPrice().multiply(BigDecimal.valueOf(i.getQty())))
            .reduce(BigDecimal.ZERO, BigDecimal::add);
        if (total.compareTo(new BigDecimal("10000")) > 0) {
            // Fraud check — this is domain logic!
            requiresManualApproval(cmd);
        }
        ...
    }
}
```

**Fix:** Business rules belong in domain entities, value objects, or domain services. Application services coordinate — they load, call, persist, and publish.

```java
// Good — application service only orchestrates
public class PlaceOrderService {
    public OrderResult placeOrder(PlaceOrderCommand cmd) {
        Customer customer = customerRepo.findById(cmd.customerId());
        Order order = Order.create(customer.getId(), mapItems(cmd.items()));
        order.place();  // domain logic lives here
        orderRepo.save(order);
        eventPublisher.publishAll(order.pullEvents());
        return OrderResult.from(order);
    }
}
```

---

## God Aggregate

**Symptom:** One aggregate that contains every entity in the system — `Order` contains `Customer`, `Product`, `Payment`, `Shipment`, and `Invoice`.

**Problem:** Enormous consistency boundary. Every operation locks the entire aggregate. Transactions fail under any concurrent load. Performance degrades. Hard to evolve independently.

```java
// Bad — too much inside one aggregate
public class Order {
    private Customer customer;       // Should be referenced by ID only
    private List<Product> products;  // Product is its own aggregate
    private Payment payment;         // Payment is its own aggregate
    private Shipment shipment;       // Shipment is its own aggregate
}
```

**Fix:** Reference other aggregates by **ID only**. Load them separately when needed. Connect them via domain events.

```java
// Good — minimal aggregate, references by ID
public class Order {
    private String id;
    private String customerId;       // ID reference only
    private List<OrderItem> items;   // Internal value objects
    private OrderStatus status;
    private Money total;
}
```

---

## Sharing Aggregates Across Bounded Contexts

**Symptom:** The `Order` aggregate from the Order context is imported and used directly in the Shipping context.

**Problem:** The two contexts are now tightly coupled. A change to `Order` can break the Shipping context. The `Order` concept means different things in each context.

```java
// Bad — shipping context imports Order from order context
import com.example.ordercontext.domain.Order;  // Wrong!

public class ShipmentService {
    public Shipment createShipment(Order order) { ... }
}
```

**Fix:** Each Bounded Context has its own model. Translate between them via an Anti-Corruption Layer. Reference by ID only.

```java
// Good — Shipping context has its own model
public class ShipmentOrder {
    private String orderId;           // Reference by ID
    private String shippingAddress;   // Only what Shipping needs
    private List<ShipmentItem> items;
}

// ACL translates at the boundary
public class OrderEventHandler {
    public void on(OrderPlacedEvent event) {
        ShipmentOrder shipmentOrder = translator.fromOrderEvent(event);
        shipmentService.createShipment(shipmentOrder);
    }
}
```

---

## Using ORM Entities as Domain Entities

**Symptom:** JPA `@Entity` / GORM model classes are used directly as domain objects throughout the application.

```java
// Bad — JPA annotations pollute domain model
@Entity
@Table(name = "orders")
public class Order {
    @Id
    @GeneratedValue
    private Long id;

    @OneToMany(cascade = CascadeType.ALL, fetch = FetchType.LAZY)
    private List<OrderItem> items;
    // ORM concerns mixed with domain logic
}
```

**Problem:** Domain model is polluted with persistence concerns (`@Transient`, `@Column`, lazy loading traps, proxies). Can't test domain logic without a database context. ORM behaviour (lazy loading, cascade, dirty checking) leaks into business logic.

**Fix:** Keep domain entities and ORM entities separate. Map between them in the persistence adapter.

```java
// Good — clean domain entity, no framework annotations
public class Order {
    private String id;
    private List<OrderItem> items;
    public void place() { ... }
}

// Separate JPA entity in the adapter layer
@Entity
@Table(name = "orders")
class OrderJpaEntity {
    @Id Long id;
    String publicId;
    String status;
    @OneToMany List<OrderItemJpaEntity> items;
}

// Mapper in the adapter
class OrderPersistenceMapper {
    Order toDomain(OrderJpaEntity entity) { ... }
    OrderJpaEntity toEntity(Order order) { ... }
}
```

---

## Ubiquitous Language Violations

**Symptom:** Code uses technical jargon or generic terms instead of the business language. Developers use different terms than domain experts.

```java
// Bad — technical names, not business names
public class UserOrderRecord { ... }
public void processTransaction() { ... }
public class DataManager { ... }
public void handleRequest() { ... }

// Good — mirrors business language
public class Order { ... }
public void placeOrder() { ... }
public class OrderFulfillmentService { ... }
public void confirmPayment() { ... }
```

**Fix:** Every class, method, and variable name should come from conversations with domain experts. Build and maintain a domain glossary. Review code in domain expert walkthroughs.

---

## Repository Containing Business Logic

**Symptom:** Domain rules implemented inside the repository — filtering, validation, or state transitions happen in the data access layer.

```java
// Bad — business rule inside repository
public class OrderJpaRepository {
    public List<Order> findEligibleForDiscount(String customerId) {
        return em.createQuery(
            "FROM Order WHERE customerId = :id AND totalAmount > 1000 AND status = 'CONFIRMED'"
        ).getResultList();
        // "eligible for discount" is a business concept, not a query concern
    }
}
```

**Problem:** Business logic is buried in SQL/queries. Can't be tested without a database. Can't be reused. Violates the dependency rule — domain rules should not depend on persistence.

**Fix:** The repository fetches data; the domain decides what to do with it. Express business concepts as domain specifications or methods.

```java
// Good — repository only queries; domain defines eligibility
public interface OrderRepository {
    List<Order> findByCustomerId(String customerId);
}

// Domain service or specification
public class DiscountEligibilityService {
    public List<Order> findEligible(List<Order> orders) {
        return orders.stream()
            .filter(o -> o.isConfirmed() && o.getTotal().isGreaterThan(Money.of(1000)))
            .toList();
    }
}
```

---

## Domain Events Published Before Persistence

**Symptom:** Events are published (to a message broker) before the aggregate state is saved to the database.

**Problem:** The event is published, then the DB write fails. Other services react to an event for a state change that never actually happened. Impossible to roll back.

```java
// Bad — event published before commit
public void placeOrder(PlaceOrderCommand cmd) {
    Order order = Order.create(...);
    order.place();
    eventPublisher.publish(order.pullEvents());  // published first!
    orderRepository.save(order);                 // if this fails, event already sent
}
```

**Fix:** Persist first, publish after. Use the Transactional Outbox pattern for guaranteed delivery.

```java
// Good — persist first
@Transactional
public void placeOrder(PlaceOrderCommand cmd) {
    Order order = Order.create(...);
    order.place();
    orderRepository.save(order);                 // persist first
    eventPublisher.publish(order.pullEvents());  // publish after successful commit
}
```

**Best practice — Transactional Outbox:** Save events to an `outbox` table in the same transaction as the aggregate. A background publisher reads from the outbox and sends to the broker.

---

## Ignoring Bounded Contexts (One Model to Rule Them All)

**Symptom:** One shared domain model is used across the entire system. A `Customer` class is imported by all services.

**Problem:** The model bloats to satisfy every consumer's needs. A change in one context's requirements forces changes to the shared model and redeploys of every service that uses it. A `Customer` in billing is different from a `Customer` in support.

**Fix:** Each Bounded Context has its own model. Accept that the same real-world concept will have multiple representations. Use Context Mapping to define how they relate. See [[../Architecture/DDD-Strategic-Design|DDD Strategic Design]].

---

## Related
- [[Code-Anti-Patterns|Code Anti-Patterns]]
- [[Architecture-Anti-Patterns|Architecture Anti-Patterns]]
- [[../Architecture/DDD-Tactical-Design|DDD Tactical Design]]
- [[../Architecture/DDD-Strategic-Design|DDD Strategic Design]]
