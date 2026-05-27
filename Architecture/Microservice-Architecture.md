# Microservice Architecture

---

## Definition

A microservice is an **independently deployable** service that:
- Owns a single bounded business capability.
- Has its own data store (database-per-service).
- Communicates with other services only via well-defined APIs or events.
- Can be deployed, scaled, and failed independently.

---

## Core Principles

| Principle | Meaning |
|-----------|---------|
| **Single Responsibility** | One service = one business capability |
| **Autonomy** | Can be deployed without coordinating with other services |
| **Data Ownership** | Each service owns its data; no shared databases |
| **Design for Failure** | Expect downstream services to fail; handle it gracefully |
| **Decentralized Governance** | Teams choose their own tech stack per service |
| **Smart Endpoints, Dumb Pipes** | Business logic lives in services, not in the message broker |
| **Observable by Default** | Logs, metrics, and traces built in from day one |

---

## Service Decomposition

### By Business Capability (Preferred)
Align service boundaries to what the business does, not to technical layers.

```
Order Service        → place, track, cancel orders
Inventory Service    → stock levels, reservations
Payment Service      → charge, refund, reconcile
Notification Service → email, SMS, push
Customer Service     → profiles, preferences, addresses
```

### By DDD Bounded Context
Each Bounded Context maps to one or more services. See [[DDD-Strategic-Design|DDD Strategic Design]].

### Warning Signs of Wrong Decomposition
- Services that always change together → should be one service.
- Services that always call each other synchronously → boundary is wrong.
- One team owns many small services with no clear domain separation → too fine-grained.

---

## Communication Patterns

### Synchronous (Request / Response)

Use for **queries** and operations where the caller needs an immediate result.

| Protocol | When to Use |
|----------|-------------|
| **REST** | External-facing APIs, simple CRUD, wide client compatibility |
| **gRPC** | Internal service-to-service, high throughput, strong typing needed |
| **GraphQL** | BFF (Backend for Frontend) aggregating multiple services |

```
Client → API Gateway → Order Service → [sync] → Inventory Service
```

**Downsides:** Tight temporal coupling — if Inventory is down, Order fails.

### Asynchronous (Event-Driven)

Use for **commands** and operations where eventual consistency is acceptable.

```
Order Service → publishes → OrderPlaced event → Kafka
                                                      → Inventory Service (reserves stock)
                                                      → Notification Service (confirms email)
                                                      → Analytics Service (records event)
```

**Advantages:** Loose coupling, higher resilience, natural audit log.
**Downsides:** Eventual consistency, harder to debug, out-of-order delivery.

### Choosing Between Sync and Async

| Prefer Sync | Prefer Async |
|-------------|--------------|
| Caller needs immediate response | Fire-and-forget operations |
| User is waiting | Cross-service side effects |
| Strong consistency required | Long-running workflows |
| Simple request/response | Fan-out to multiple consumers |

---

## API Gateway

The single entry point for all external clients.

```
Client
  ↓
API Gateway
  ├── /v1/orders  →  Order Service
  ├── /v1/users   →  User Service
  └── /v1/catalog →  Catalog Service
```

**Responsibilities:**
- TLS termination
- Authentication / JWT validation
- Rate limiting and throttling
- Request routing
- Request/response transformation
- Logging and tracing injection (`X-Request-ID`, `traceparent`)

**Do NOT put business logic in the API Gateway.**

---

## Resilience Patterns

### Circuit Breaker

Prevents cascading failures when a downstream service is unhealthy.

```
States:  CLOSED → (failures exceed threshold) → OPEN → (timeout) → HALF-OPEN → (success) → CLOSED
                                                   ↓ (failure)                              ↑
                                                 OPEN ←────────────────────────────────────┘
```

- **CLOSED**: requests pass through normally.
- **OPEN**: all requests fail fast (no call made to downstream).
- **HALF-OPEN**: one probe request — if it succeeds, move to CLOSED; if it fails, stay OPEN.

Tools: Resilience4j (Java), `go-resilience` / custom (Go).

### Retry with Exponential Backoff

```
Attempt 1: immediately
Attempt 2: 1s
Attempt 3: 2s
Attempt 4: 4s + jitter
→ give up, return error or fallback
```

Only retry **idempotent** operations. Never retry writes blindly without idempotency keys.

### Bulkhead

Isolate resource pools so a slow downstream doesn't exhaust all threads/connections.

```
Order Service
  ├── Thread pool A (10) → Payment Service
  └── Thread pool B (10) → Inventory Service
```

### Timeout

Every outgoing call must have an explicit timeout. Never rely on defaults.

```
External call timeout:  3–5 seconds
Internal service call:  1–2 seconds
DB query timeout:       500ms–2 seconds
```

### Fallback

Define what to return when a downstream is unavailable:

```
Inventory check fails → assume available (optimistic) and let order proceed
                     → or return cached last-known stock level
                     → or return 503 with Retry-After
```

---

## Distributed Transactions — Saga Pattern

Never use distributed 2-phase commit (2PC) in microservices. Use Sagas instead.

### Choreography-Based Saga
Each service reacts to events and publishes its own events. No central coordinator.

```
OrderService    → publishes OrderPlaced
InventoryService → hears OrderPlaced → reserves stock → publishes StockReserved
PaymentService  → hears StockReserved → charges card → publishes PaymentCompleted
OrderService    → hears PaymentCompleted → confirms order → publishes OrderConfirmed

On failure:
PaymentService  → publishes PaymentFailed
InventoryService → hears PaymentFailed → releases stock → publishes StockReleased
OrderService    → hears StockReleased → cancels order
```

**Good for:** Simple flows with few steps.
**Bad for:** Complex flows — hard to track overall state.

### Orchestration-Based Saga
A central saga orchestrator drives the flow by sending commands and receiving replies.

```
SagaOrchestrator
  → command: ReserveStock       → InventoryService
  ← reply:   StockReserved
  → command: ChargePayment      → PaymentService
  ← reply:   PaymentCompleted
  → command: ConfirmOrder       → OrderService
  ← reply:   OrderConfirmed
```

**Good for:** Complex flows, easier to visualize, centralized compensation logic.
**Bad for:** Orchestrator becomes a bottleneck; coupling through the coordinator.

### Compensating Transactions
Every step in a saga must have a **compensating action** that undoes it:

| Forward Action | Compensating Action |
|---------------|---------------------|
| `ReserveStock` | `ReleaseStockReservation` |
| `ChargePayment` | `RefundPayment` |
| `CreateShipment` | `CancelShipment` |

---

## Database Per Service

Each service owns its own database schema/instance. No sharing.

```
Order Service    → orders_db (PostgreSQL)
Inventory Service → inventory_db (PostgreSQL)
Product Catalog  → catalog_db (MongoDB)
Session Store    → sessions (Redis)
```

### Cross-Service Data Queries

Since you can't JOIN across service databases, use:

1. **API Composition** — gateway calls multiple services and combines results.
2. **CQRS / Read Model** — publish events to build a denormalized read store.
3. **Event-sourced projection** — replay events to build cross-service views.

---

## CQRS (Command Query Responsibility Segregation)

Separate the write model (commands) from the read model (queries).

```
Write side:
  POST /orders → Command Handler → Domain Model → Event Store / DB

Read side:
  GET /orders → Query Handler → Read Model (optimized for queries)

Sync:
  Domain Event → Event Handler → Updates Read Model
```

**When to use:** High read/write ratio imbalance, complex read requirements, event sourcing.
**When NOT to use:** Simple CRUD services — CQRS adds significant complexity.

---

## Service Discovery

Services need to find each other without hardcoded addresses.

| Approach | How |
|----------|-----|
| **DNS-based** (Kubernetes) | Services get a stable DNS name: `order-service.default.svc.cluster.local` |
| **Client-side discovery** | Client queries a service registry (Eureka, Consul) and load-balances itself |
| **Server-side discovery** | Load balancer (Nginx, Envoy) handles routing — client calls one address |

In Kubernetes: use DNS-based discovery via `Service` resources. No need for Eureka/Consul.

---

## Service Mesh (Advanced)

For large deployments, a service mesh (Istio, Linkerd) handles cross-cutting concerns in a sidecar proxy:

- mTLS between all services automatically
- Retries, timeouts, circuit breaking configured centrally
- Distributed tracing without code changes
- Traffic splitting for canary deployments

---

## Versioning & Contracts

- Version all service APIs (see [[../Common/API-Design|API Design]]).
- Use **consumer-driven contract tests** (Pact) to verify compatibility before deploying.
- Never make breaking changes in a minor version — add a new version.
- Use the **expand-contract** pattern for zero-downtime schema changes:
  1. Expand: add new field (backward-compatible).
  2. Deploy all consumers to use new field.
  3. Contract: remove old field.

---

## Observability in Microservices

Distributed systems need all three pillars — more than monoliths do.

- **Tracing**: every request must carry a `traceparent` header through all services.
- **Correlation ID**: log `traceId` and `requestId` in every log line.
- **Centralized logging**: aggregate all service logs into one system (ELK, Loki).
- **Distributed metrics**: aggregate into Prometheus/Grafana with service labels.

See [[../Common/Observability|Observability]] and [[../Common/Logging-Standard|Logging Standard]].

---

## When NOT to Use Microservices

Microservices have a high operational cost. Consider a **modular monolith** first if:

- Team size < 8 engineers.
- Domain boundaries are not yet clear.
- You don't have mature CI/CD and observability.
- Startup / MVP phase — optimize for speed of iteration.

**Modular monolith → microservices** is a valid migration path. The inverse is painful.

---

## Related
- [[DDD-Strategic-Design|DDD Strategic Design]]
- [[DDD-Tactical-Design|DDD Tactical Design]]
- [[../Common/Observability|Observability]]
- [[../Common/API-Design|API Design]]
- [[../Java/Clean-Architecture-Repo-Structure|Java Clean Architecture]]
- [[../Golang/Clean-Architecture-Repo-Structure|Golang Clean Architecture]]
