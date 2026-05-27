# Architecture Anti-Patterns

Common mistakes in microservice and distributed system design.

---

## Distributed Monolith

**Symptom:** Multiple services that must always be deployed together because they share a database, share code libraries with domain logic, or fail if any one of them is down.

**Problem:** You get the worst of both worlds — the operational complexity of microservices with none of the independent deployability.

**Signals:**
- Services share the same database schema (reading/writing each other's tables).
- Deploying service A always requires deploying service B.
- A bug in one service takes down the entire system.
- Services import each other's domain model classes directly.

**Fix:** Enforce strict boundaries. Each service owns its data. Communicate only via APIs or events. If services must always deploy together, merge them into one.

---

## Shared Database

**Symptom:** Multiple microservices read and write the same database tables.

**Problem:** One service's schema change breaks others. No independent deployability. No clear data ownership. Testing requires the full database.

```
Order Service   ──┐
                  ├──► shared_db.orders  ◄── WRONG
Inventory Service─┘
```

**Fix:** Each service owns its own schema (or separate database). Cross-service data access must go through the owning service's API or via domain events.

```
Order Service   ──► orders_db        (owns order data)
Inventory Service ──► inventory_db   (owns stock data)
Order Service asks Inventory Service via API for stock levels
```

---

## Chatty Services

**Symptom:** A single user-facing operation triggers a long chain of synchronous calls between services (A → B → C → D → E), each waiting for the previous.

**Problem:** Latency compounds. One slow or failed service breaks the entire chain. Temporal coupling.

```
Request: 100ms + 80ms + 120ms + 60ms + 90ms = 450ms minimum
         + network overhead on each hop
```

**Fix:**
- Use async/event-driven patterns for cross-service side effects.
- Use API composition at the gateway to fan-out in parallel, not sequentially.
- Reconsider service boundaries — if A always needs B needs C, they may belong together.
- Cache read data that crosses service boundaries frequently.

---

## The Mega Service

**Symptom:** One service that handles many unrelated business capabilities. Essentially a monolith deployed as a "service".

**Problem:** Large team bottleneck, slow deployments, large blast radius on failure. Defeats the purpose of microservices.

**Signals:**
- Service has 50+ REST endpoints.
- Multiple teams own different parts of the same service.
- The service has its own internal layered architecture with multiple "modules".

**Fix:** Decompose by Bounded Context. Each service = one business capability. See [[../Architecture/DDD-Strategic-Design|DDD Strategic Design]].

---

## Nano Services

**Symptom:** Services so small they handle a single CRUD operation (e.g., `get-user-name-service`).

**Problem:** Explosion of services to manage. Network overhead for simple operations. Transactions across nano-services become complex sagas. More infrastructure than product.

**Fix:** A service should own a complete business capability with its own data model, not a single function. If a service has no domain logic and just wraps a DB table, it's too small.

---

## Synchronous Call Chains

**Symptom:** Service A calls B synchronously, which calls C synchronously, which calls D. The original request blocks for the entire chain.

**Problem:** Cascading failures. If D is slow, everything slows down. Tight runtime coupling.

```
User Request → Order Service → Payment Service → Fraud Service → Risk DB
                                              (blocked, waiting)
```

**Fix:** Identify which downstream calls are **required for the response** (keep sync) vs. **side effects** (make async). Introduce timeouts and circuit breakers on every sync call.

---

## Hardcoded Service Addresses

**Symptom:** Service URLs or IPs are hardcoded in application code or config files committed to source control.

**Problem:** Can't move services without redeploying callers. Different environments require code changes. Breaks in cloud environments where IPs change.

**Fix:** Use service discovery (DNS in Kubernetes, Consul, Eureka). Inject service URLs as environment variables. Never commit hostnames/IPs.

---

## Direct Cross-Service Database Access

**Symptom:** Service A connects directly to Service B's database to query or write data.

**Problem:** Hidden coupling. Schema changes in B silently break A. No enforcement of B's domain rules. Bypasses B's validation and business logic.

**Fix:** Never. Access another service's data only through its published API.

---

## Event-Driven Spaghetti

**Symptom:** Events trigger other events trigger other events in a tangled chain with no clear ownership or flow. Nobody knows what happens when a `UserCreated` event fires.

**Problem:** Impossible to trace a business transaction. Side effects are invisible. Adding a new consumer silently changes system behaviour.

**Fix:**
- Document event flows explicitly (event storming diagram).
- Each event should have one clear owner.
- Use choreography for simple flows; use orchestration (Saga) for complex multi-step flows.
- Never publish an event in response to another event without a business reason.

---

## Saga Anti-Patterns

### Missing Compensating Transactions
Starting a saga without defining what to do when a step fails.

**Fix:** Before implementing a saga, define the compensating action for every step.

| Step | Compensation |
|------|-------------|
| `ReserveStock` | `ReleaseReservation` |
| `ChargePayment` | `RefundPayment` |
| `CreateShipment` | `CancelShipment` |

### Saga Too Long
A saga with 10+ steps is trying to maintain ACID semantics across too many services.

**Fix:** Re-examine service boundaries. Consider merging tightly coupled services. Break the saga into smaller sub-sagas.

### Saga Without Idempotency
Retrying failed saga steps without idempotency guards causes double-charges, double-reservations.

**Fix:** Every saga step must be idempotent. Use idempotency keys. Check "was this already done?" before doing it.

---

## Versioning Anti-Patterns

### Breaking Changes Without a New Version
Changing a field name, removing a field, or changing a response type in an existing API version.

**Fix:** Never break a published version. Use expand-contract: add new fields first, migrate consumers, then remove old fields — all within the same major version.

### Too Many Versions Active
Running v1, v2, v3, v4 simultaneously with minimal differences.

**Fix:** Deprecate and sunset old versions on a clear schedule. Publish `Deprecation` and `Sunset` headers. Actively migrate consumers.

---

## No Bulkhead / Shared Thread Pools

**Symptom:** All downstream calls share the same thread pool. A slow downstream (e.g., analytics service) exhausts threads, making the entire service unresponsive.

**Fix:** Use separate thread pools (bulkheads) per downstream dependency. A slow analytics service should not starve the payment service calls.

---

## Observability as an Afterthought

**Symptom:** Services deployed to production with no structured logs, no metrics, no distributed tracing.

**Problem:** When something goes wrong (and it will), you have no way to understand what happened, which service failed, or how long it took.

**Fix:** Logs, metrics, and tracing are not optional. Build them in from day one. See [[../Common/Observability|Observability]].

---

## Related
- [[Code-Anti-Patterns|Code Anti-Patterns]]
- [[DDD-Anti-Patterns|DDD Anti-Patterns]]
- [[../Architecture/Microservice-Architecture|Microservice Architecture]]
- [[../Architecture/DDD-Strategic-Design|DDD Strategic Design]]
