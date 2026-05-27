# Golang Clean Architecture Repo Structure

Applies Clean Architecture and Domain-Driven Design principles to a Go microservice.

---

## Core Principle

Dependencies point **inward only**. The domain layer has zero external dependencies. Everything else adapts to it.

```
cmd / infrastructure  →  adapter  →  usecase  →  domain
     (outermost)                                 (innermost)
```

---

## Layer Responsibilities

| Layer | Directory | Responsibility |
|-------|-----------|----------------|
| **Domain** | `internal/domain` | Entities, value objects, domain errors, repository interfaces, domain events |
| **Use Case** | `internal/usecase` | Application business rules, orchestration, input/output port interfaces |
| **Adapter** | `internal/adapter` | HTTP handlers, gRPC servers, message consumers, persistence implementations |
| **Infrastructure** | `internal/infrastructure` | DB drivers, Kafka clients, external API clients, config loading |
| **Entry Point** | `cmd/` | `main.go` — wires everything together via DI |

---

## Directory Structure

```
order-service/
│
├── cmd/
│   └── server/
│       └── main.go                  # Wires DI, starts HTTP server
│
├── internal/
│   │
│   ├── domain/                      # Innermost — pure Go, zero external deps
│   │   ├── order.go                 # Aggregate root entity + business methods
│   │   ├── order_item.go            # Entity
│   │   ├── order_status.go          # Enum / Value Object
│   │   ├── money.go                 # Value Object
│   │   ├── event.go                 # Domain events
│   │   ├── errors.go                # ErrNotFound, ErrInvalidState, etc.
│   │   └── repository.go            # Repository interface (Port)
│   │
│   ├── usecase/                     # Application layer
│   │   ├── port/
│   │   │   ├── input.go             # Input port interfaces (use case contracts)
│   │   │   └── output.go            # Output port interfaces (repo, notifier, etc.)
│   │   ├── place_order.go           # PlaceOrder use case implementation
│   │   ├── get_order.go             # GetOrder use case implementation
│   │   └── dto.go                   # Command/Query/Result structs
│   │
│   ├── adapter/
│   │   ├── http/                    # Driving adapter — HTTP
│   │   │   ├── handler/
│   │   │   │   ├── order_handler.go
│   │   │   │   └── middleware/
│   │   │   │       ├── auth.go
│   │   │   │       └── logging.go
│   │   │   ├── request/
│   │   │   │   └── place_order_request.go
│   │   │   ├── response/
│   │   │   │   └── order_response.go
│   │   │   └── router.go
│   │   ├── messaging/               # Driving adapter — message consumer
│   │   │   └── order_event_consumer.go
│   │   └── persistence/             # Driven adapter — database
│   │       ├── order_repository.go  # Implements domain.OrderRepository
│   │       ├── order_model.go       # DB model (different from domain entity)
│   │       └── mapper.go
│   │
│   └── infrastructure/              # Wiring and external concerns
│       ├── config/
│       │   └── config.go            # Loads env / config files
│       ├── database/
│       │   └── postgres.go          # DB connection setup
│       ├── messaging/
│       │   └── kafka.go             # Kafka producer/consumer setup
│       └── logger/
│           └── logger.go
│
├── pkg/                             # Shared, reusable packages (no domain logic)
│   ├── apierror/                    # Standard API error types
│   ├── httputil/                    # HTTP helpers
│   └── timeutil/
│
├── api/                             # API contracts
│   ├── openapi/
│   │   └── order-service.yaml       # OpenAPI spec
│   └── proto/                       # gRPC proto files
│       └── order.proto
│
├── migrations/                      # SQL migration files
│   ├── 001_create_orders.up.sql
│   └── 001_create_orders.down.sql
│
├── test/
│   └── integration/                 # Integration / E2E tests
│       └── order_it_test.go
│
├── Dockerfile
├── docker-compose.yml
├── Makefile
├── go.mod
└── go.sum
```

---

## Key Code Examples

### Domain Layer — Pure Logic

```go
// internal/domain/order.go
package domain

import (
    "errors"
    "time"
)

type Order struct {
    id         string
    customerID string
    items      []OrderItem
    status     OrderStatus
    createdAt  time.Time
}

func NewOrder(customerID string, items []OrderItem) (*Order, error) {
    if len(items) == 0 {
        return nil, ErrEmptyOrder
    }
    return &Order{
        id:         newID(),
        customerID: customerID,
        items:      items,
        status:     StatusPending,
        createdAt:  time.Now().UTC(),
    }, nil
}

func (o *Order) Cancel() error {
    if o.status == StatusDelivered {
        return ErrCannotCancelDelivered
    }
    o.status = StatusCancelled
    return nil
}
```

### Domain Repository Interface

```go
// internal/domain/repository.go
package domain

import "context"

type OrderRepository interface {
    FindByID(ctx context.Context, id string) (*Order, error)
    Save(ctx context.Context, order *Order) error
    Delete(ctx context.Context, id string) error
}
```

### Use Case

```go
// internal/usecase/place_order.go
package usecase

import (
    "context"
    "github.com/example/order-service/internal/domain"
    "github.com/example/order-service/internal/usecase/port"
)

type placeOrderUseCase struct {
    orderRepo domain.OrderRepository
    notifier  port.CustomerNotifier
}

func NewPlaceOrderUseCase(repo domain.OrderRepository, notifier port.CustomerNotifier) port.PlaceOrderUseCase {
    return &placeOrderUseCase{orderRepo: repo, notifier: notifier}
}

func (uc *placeOrderUseCase) Execute(ctx context.Context, cmd PlaceOrderCommand) (*OrderResult, error) {
    items := mapToOrderItems(cmd.Items)
    order, err := domain.NewOrder(cmd.CustomerID, items)
    if err != nil {
        return nil, err
    }
    if err := uc.orderRepo.Save(ctx, order); err != nil {
        return nil, err
    }
    _ = uc.notifier.NotifyOrderPlaced(ctx, order.ID())
    return mapToResult(order), nil
}
```

### HTTP Handler — Thin Adapter

```go
// internal/adapter/http/handler/order_handler.go
package handler

import (
    "net/http"
    "github.com/example/order-service/internal/usecase"
    "github.com/example/order-service/internal/usecase/port"
)

type OrderHandler struct {
    placeOrder port.PlaceOrderUseCase
}

func (h *OrderHandler) PlaceOrder(w http.ResponseWriter, r *http.Request) {
    var req request.PlaceOrderRequest
    if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
        writeError(w, http.StatusBadRequest, "INVALID_REQUEST", err.Error())
        return
    }
    result, err := h.placeOrder.Execute(r.Context(), mapToCommand(req))
    if err != nil {
        handleUseCaseError(w, err)
        return
    }
    writeJSON(w, http.StatusCreated, mapToResponse(result))
}
```

### Wire Everything in main.go

```go
// cmd/server/main.go
func main() {
    cfg := config.Load()
    db := database.Connect(cfg.DatabaseURL)
    
    orderRepo := persistence.NewOrderRepository(db)
    notifier := notification.NewEmailNotifier(cfg.SMTPConfig)
    
    placeOrderUC := usecase.NewPlaceOrderUseCase(orderRepo, notifier)
    getOrderUC := usecase.NewGetOrderUseCase(orderRepo)
    
    orderHandler := handler.NewOrderHandler(placeOrderUC, getOrderUC)
    router := adapter.NewRouter(orderHandler)
    
    server := &http.Server{Addr: cfg.Port, Handler: router}
    log.Fatal(server.ListenAndServe())
}
```

---

## Dependency Rule Summary

```
main.go         → wires everything (only file that imports all layers)
adapter/        → imports usecase ports and domain types
usecase/        → imports domain types and defines its own ports
domain/         → imports nothing from this codebase
```

---

## Project Configuration Files

### Makefile

```makefile
.PHONY: build test lint migrate

build:
	go build -o bin/server ./cmd/server

test:
	go test ./internal/... -cover

lint:
	golangci-lint run ./...

migrate:
	migrate -path ./migrations -database $(DATABASE_URL) up
```

---

## Related
- [[Naming-Convention|Golang Naming Convention]]
- [[../Java/Clean-Architecture-Repo-Structure|Java Clean Architecture]]
