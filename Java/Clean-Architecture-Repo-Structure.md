# Java Clean Architecture Repo Structure

Based on Robert C. Martin's Clean Architecture principles applied to a Spring Boot service.

---

## Core Principle

Dependencies point **inward only**. The domain layer has zero dependencies on frameworks, databases, or delivery mechanisms.

```
Frameworks & Drivers  →  Interface Adapters  →  Application  →  Domain
      (outermost)                                               (innermost)
```

---

## Layer Responsibilities

| Layer | Package | Responsibility |
|-------|---------|----------------|
| **Domain** | `domain` | Entities, value objects, domain events, repository interfaces, domain services |
| **Application** | `application` | Use cases (interactors), application services, ports (interfaces) |
| **Adapter** | `adapter` | Controllers, presenters, gateway implementations, mappers |
| **Infrastructure** | `infrastructure` | DB config, JPA repos, HTTP clients, messaging, caching |

---

## Directory Structure

```
src/
└── main/
    └── java/
        └── com/example/orderservice/
            │
            ├── domain/                          # Innermost — pure Java, no framework deps
            │   ├── model/
            │   │   ├── Order.java               # Aggregate root (entity)
            │   │   ├── OrderItem.java           # Entity
            │   │   ├── OrderStatus.java         # Enum / Value Object
            │   │   └── Money.java               # Value Object
            │   ├── event/
            │   │   └── OrderPlacedEvent.java
            │   ├── exception/
            │   │   └── OrderNotFoundException.java
            │   └── repository/
            │       └── OrderRepository.java     # Interface only (Port)
            │
            ├── application/                     # Use cases and ports
            │   ├── port/
            │   │   ├── in/                      # Driving ports (use case interfaces)
            │   │   │   ├── PlaceOrderUseCase.java
            │   │   │   └── GetOrderUseCase.java
            │   │   └── out/                     # Driven ports (output interfaces)
            │   │       ├── LoadOrderPort.java
            │   │       ├── SaveOrderPort.java
            │   │       └── NotifyCustomerPort.java
            │   ├── service/                     # Use case implementations
            │   │   ├── PlaceOrderService.java
            │   │   └── GetOrderService.java
            │   └── dto/                         # Application-level DTOs (command/query)
            │       ├── PlaceOrderCommand.java
            │       └── OrderResult.java
            │
            ├── adapter/                         # Interface adapters
            │   ├── in/
            │   │   └── web/                     # HTTP layer
            │   │       ├── OrderController.java
            │   │       ├── request/
            │   │       │   └── PlaceOrderRequest.java
            │   │       ├── response/
            │   │       │   └── OrderResponse.java
            │   │       └── mapper/
            │   │           └── OrderWebMapper.java
            │   └── out/
            │       ├── persistence/             # DB adapters (implement output ports)
            │       │   ├── OrderPersistenceAdapter.java
            │       │   ├── OrderJpaEntity.java
            │       │   ├── OrderJpaRepository.java
            │       │   └── OrderPersistenceMapper.java
            │       ├── messaging/               # Message broker adapters
            │       │   └── OrderEventPublisher.java
            │       └── notification/
            │           └── EmailNotificationAdapter.java
            │
            ├── infrastructure/                  # Framework & external config
            │   ├── config/
            │   │   ├── SecurityConfig.java
            │   │   ├── PersistenceConfig.java
            │   │   └── MessagingConfig.java
            │   └── web/
            │       ├── GlobalExceptionHandler.java
            │       └── WebMvcConfig.java
            │
            └── OrderServiceApplication.java     # Spring Boot entry point

src/
└── test/
    └── java/
        └── com/example/orderservice/
            ├── domain/
            │   └── model/
            │       └── OrderTest.java
            ├── application/
            │   └── service/
            │       └── PlaceOrderServiceTest.java    # Unit test (mocked ports)
            ├── adapter/
            │   └── in/web/
            │       └── OrderControllerTest.java      # @WebMvcTest slice
            └── integration/
                └── OrderIT.java                      # @SpringBootTest full integration
```

---

## Key Rules

### Dependency Rule
```
// ALLOWED — application depends on domain port
public class PlaceOrderService implements PlaceOrderUseCase {
    private final SaveOrderPort saveOrderPort; // interface from application.port.out
}

// FORBIDDEN — domain must NOT depend on application or adapters
public class Order {
    private OrderJpaRepository repo; // X — JPA belongs in adapter/infrastructure
}
```

### Use Case Interface Pattern (Ports)
```java
// application/port/in/PlaceOrderUseCase.java
public interface PlaceOrderUseCase {
    OrderResult placeOrder(PlaceOrderCommand command);
}

// application/service/PlaceOrderService.java
@Service
@Transactional
public class PlaceOrderService implements PlaceOrderUseCase {
    private final LoadOrderPort loadOrder;
    private final SaveOrderPort saveOrder;
    private final NotifyCustomerPort notifyCustomer;

    @Override
    public OrderResult placeOrder(PlaceOrderCommand command) {
        // pure business logic
    }
}
```

### Controller — Thin Adapter
```java
@RestController
@RequestMapping("/v1/orders")
@RequiredArgsConstructor
public class OrderController {

    private final PlaceOrderUseCase placeOrderUseCase;
    private final OrderWebMapper mapper;

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public OrderResponse placeOrder(@Valid @RequestBody PlaceOrderRequest request) {
        PlaceOrderCommand command = mapper.toCommand(request);
        OrderResult result = placeOrderUseCase.placeOrder(command);
        return mapper.toResponse(result);
    }
}
```

---

## Package-Level Dependency Enforcement

Use `ArchUnit` to enforce the dependency rule in CI:

```java
@AnalyzeClasses(packages = "com.example.orderservice")
class ArchitectureTest {

    @ArchTest
    ArchRule domainHasNoDependencyOnApplication =
        noClasses().that().resideInAPackage("..domain..")
            .should().dependOnClassesThat()
            .resideInAnyPackage("..application..", "..adapter..", "..infrastructure..");

    @ArchTest
    ArchRule applicationHasNoDependencyOnAdapters =
        noClasses().that().resideInAPackage("..application..")
            .should().dependOnClassesThat()
            .resideInAnyPackage("..adapter..", "..infrastructure..");
}
```

---

## Multi-Module Maven/Gradle Layout (Larger Services)

```
order-service/
├── order-domain/          # pom.xml — no Spring deps
├── order-application/     # pom.xml — depends on order-domain
├── order-adapter/         # pom.xml — depends on order-application
├── order-infrastructure/  # pom.xml — Spring, JPA, etc.
└── order-bootstrap/       # pom.xml — assembles everything, Spring Boot main
```

This enforces the dependency rule at the build level.

---

## Related
- [[Naming-Convention|Java Naming Convention]]
- [[../Golang/Clean-Architecture-Repo-Structure|Golang Clean Architecture]]
