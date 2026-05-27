# DDD Strategic Design

Strategic Design is the high-level practice of **understanding the business domain** and drawing boundaries that reflect it in the codebase and team structure.

---

## Why Strategic Design

Without explicit boundaries, large codebases become a **Big Ball of Mud** — everything depends on everything, and changing one thing breaks something unrelated.

Strategic Design provides tools to:
- Identify where complexity lives and invest accordingly.
- Draw explicit boundaries (Bounded Contexts) that allow teams to work independently.
- Define how different parts of the system interact.

---

## Ubiquitous Language

> Use the **same words** in code, tests, documentation, and conversations that the domain experts use.

- Every Bounded Context has its own Ubiquitous Language.
- The same word can mean different things in different contexts — and that's OK (see below).
- Build a **glossary** per context and keep it up-to-date.

```java
// Wrong — technical jargon that doesn't match business language
public class UserOrderRecord { ... }
public void processPaymentTransaction() { ... }

// Right — mirrors how the business talks
public class Order { ... }
public void placeOrder() { ... }
public void confirmPayment() { ... }
```

---

## Subdomains

Not all parts of the business are equally important. Classify each area:

| Type | Description | Investment |
|------|-------------|-----------|
| **Core Domain** | The unique competitive advantage — why the company exists | Maximum: best engineers, custom solution, event storming |
| **Supporting Subdomain** | Necessary for the core but not differentiating | Moderate: internal build or outsource |
| **Generic Subdomain** | Standard business problems solved by off-the-shelf software | Minimal: buy / SaaS / open source |

```
E-commerce example:
  Core:       Personalized recommendation engine, dynamic pricing
  Supporting: Order management, inventory tracking
  Generic:    Email delivery, payments (use Stripe), authentication (use Auth0)
```

**Focus custom engineering effort on the Core Domain.**

---

## Bounded Context

A **Bounded Context** is an explicit boundary within which a particular **Ubiquitous Language** applies consistently.

The same concept (e.g., "Customer") can have completely different meanings in different contexts:

```
Order Context:           Customer = { id, shippingAddress, orderHistory }
Marketing Context:       Customer = { id, preferences, campaignHistory }
Support Context:         Customer = { id, ticketHistory, satisfactionScore }
```

Each context has its own model. They are **not the same object** — do not share them.

### One Bounded Context ≈ One Microservice

```
Bounded Context     →    Microservice / Service
─────────────────────────────────────────────────
Order Management    →    order-service
Inventory           →    inventory-service
Payment             →    payment-service
Customer Profile    →    customer-service
Catalog             →    catalog-service
Notification        →    notification-service
```

A single context may span multiple services if justified. A service should never span multiple contexts.

---

## Context Mapping

Context Mapping defines the **relationship and integration pattern** between two Bounded Contexts.

```
[Order Context] ──────────────── [Payment Context]
                  relationship
```

### Relationship Patterns

#### Shared Kernel
Two contexts share a small, carefully maintained piece of the domain model.

```
Both contexts share the Money value object and Currency enum.
Changes to the shared kernel require agreement from both teams.
```
**Use sparingly** — creates tight coupling. Best for closely related contexts owned by the same team.

#### Customer / Supplier
One context (Supplier) provides data; the other (Customer) consumes it. The Supplier sets the terms.

```
Product Catalog (Supplier) → provides product data → Order Service (Customer)
```
The Customer team negotiates requirements with the Supplier. The Supplier accommodates what it can.

#### Conformist
The Customer must accept the Supplier's model as-is. No negotiation.

```
Order Service conforms to the Payment Gateway's API model exactly.
```
Common when integrating with external systems or internal platforms with no flexibility.

#### Anti-Corruption Layer (ACL)
A translation layer that protects a context from the model of another.

```
Our Order Context  →  [ACL: translates]  →  Legacy ERP System
```

```java
// ACL adapter — translates external model to our domain model
public class ErpOrderAdapter {
    public Order fromErpModel(ErpOrderDto erpOrder) {
        return Order.builder()
            .id(erpOrder.getOrderRef())           // different field names
            .status(mapErpStatus(erpOrder.getState()))  // different status values
            .build();
    }
}
```

**Use when:** integrating with legacy systems, external APIs, or contexts with a model that would pollute yours.

#### Open Host Service
A context exposes a well-defined protocol (API) that multiple downstream contexts can use.

```
Notification Service exposes a standard notification API that any service can call.
```

#### Published Language
A shared, well-documented exchange format (e.g., event schema, API contract) that multiple contexts agree on.

```
domain-events-schema.avsc  — shared Avro/JSON schema for all events
```

#### Separate Ways
Two contexts have no integration. Each solves its own problem independently.

Used when integration cost exceeds the benefit.

---

## Context Map Diagram

Document the relationships between all contexts visually:

```
[Customer Context] ─── Shared Kernel ─── [Identity Context]
        │
   Supplier (upstream)
        │
[Order Context] ─────── ACL ────────── [Legacy ERP]
        │
   Customer-Supplier
        │
[Payment Context] ──── Conformist ───── [Stripe API]
        │
   Open Host Service
        │
[Notification Context]
```

---

## Event Storming

A collaborative workshop technique for discovering the domain model.

### Steps

1. **Domain Events** (orange stickies) — what happened? Past tense.
   - `OrderPlaced`, `PaymentConfirmed`, `ItemShipped`, `OrderCancelled`

2. **Commands** (blue stickies) — what triggers each event?
   - `PlaceOrder` → `OrderPlaced`
   - `ConfirmPayment` → `PaymentConfirmed`

3. **Aggregates** (yellow stickies) — which entity handles the command?
   - `Order` aggregate handles `PlaceOrder`

4. **Policies / Reactions** (purple stickies) — "whenever X happens, do Y"
   - `Whenever OrderPlaced → send confirmation email`

5. **Read Models** (green stickies) — what data does the user see?
   - Order summary page, inventory dashboard

6. **External Systems** (pink stickies) — outside the domain boundary
   - Stripe, SendGrid, FedEx

### Output
- Clear picture of the domain.
- Natural Bounded Context boundaries emerge from clusters of stickies.
- Shared vocabulary becomes the Ubiquitous Language.

---

## Conway's Law

> "Organizations which design systems are constrained to produce designs which are copies of the communication structures of those organizations."

Structure your teams around Bounded Contexts — not the other way around. One team per context (ideally). Cross-team calls to change shared code are a sign that the boundaries are wrong.

---

## Related
- [[DDD-Tactical-Design|DDD Tactical Design]]
- [[Microservice-Architecture|Microservice Architecture]]
- [[../Java/Clean-Architecture-Repo-Structure|Java Clean Architecture]]
- [[../Golang/Clean-Architecture-Repo-Structure|Golang Clean Architecture]]
