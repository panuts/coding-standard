# Golang Testing

---

## Stack

| Tool | Purpose |
|------|---------|
| `testing` (stdlib) | Test runner, benchmarks, examples |
| `testify/assert` | Fluent assertions |
| `testify/require` | Assertions that stop the test on failure |
| `testify/mock` | Mocking |
| `mockery` | Mock code generation from interfaces |
| `Testcontainers-Go` | Real Docker containers in tests |
| `httptest` (stdlib) | HTTP server/client testing |

```go
// go.mod
require (
    github.com/stretchr/testify v1.9.0
    github.com/testcontainers/testcontainers-go v0.28.0
)
```

---

## Table-Driven Tests

The idiomatic Go testing pattern.

```go
func TestCalculateDiscount(t *testing.T) {
    tests := []struct {
        name     string
        tier     CustomerTier
        price    float64
        expected float64
    }{
        {"standard — no discount",    TierStandard, 100, 100},
        {"premium — 10% discount",   TierPremium,  100, 90},
        {"vip — 20% discount",       TierVIP,      100, 80},
        {"zero price — no discount", TierPremium,  0,   0},
    }

    for _, tc := range tests {
        t.Run(tc.name, func(t *testing.T) {
            result := calculateDiscount(tc.price, tc.tier)
            assert.Equal(t, tc.expected, result)
        })
    }
}
```

---

## Arrange / Act / Assert

```go
func TestPlaceOrder_SucceedsWithValidInput(t *testing.T) {
    // Arrange
    repo := &mockOrderRepository{}
    notifier := &mockCustomerNotifier{}
    svc := NewPlaceOrderService(repo, notifier)

    cmd := PlaceOrderCommand{
        CustomerID: "cust-1",
        Items:      []OrderItemCommand{{ProductID: "prod-1", Quantity: 2}},
    }
    repo.On("Save", mock.Anything, mock.AnythingOfType("*domain.Order")).Return(nil)
    notifier.On("NotifyOrderPlaced", mock.Anything, "cust-1", mock.AnythingOfType("string")).Return(nil)

    // Act
    result, err := svc.Execute(context.Background(), cmd)

    // Assert
    require.NoError(t, err)
    assert.Equal(t, OrderStatusPending, result.Status)
    repo.AssertExpectations(t)
    notifier.AssertExpectations(t)
}
```

---

## Generating Mocks with `mockery`

```bash
# Install
go install github.com/vektra/mockery/v2@latest

# Generate mocks for all interfaces in a package
mockery --all --dir internal/domain --output internal/mocks --outpkg mocks
```

```go
// Generated mock usage
repo := mocks.NewOrderRepository(t)
repo.On("FindByID", ctx, "ord-1").Return(&domain.Order{ID: "ord-1"}, nil)
repo.On("FindByID", ctx, "missing").Return(nil, domain.ErrNotFound)
```

---

## Testing HTTP Handlers

```go
func TestOrderHandler_PlaceOrder(t *testing.T) {
    // Arrange
    uc := &mockPlaceOrderUseCase{}
    handler := NewOrderHandler(uc)

    body := `{"customerId":"cust-1","items":[{"productId":"prod-1","quantity":2}]}`
    req := httptest.NewRequest(http.MethodPost, "/v1/orders", strings.NewReader(body))
    req.Header.Set("Content-Type", "application/json")
    w := httptest.NewRecorder()

    uc.On("Execute", mock.Anything, mock.AnythingOfType("PlaceOrderCommand")).
        Return(&OrderResult{OrderID: "ord-1", Status: OrderStatusPending}, nil)

    // Act
    handler.PlaceOrder(w, req)

    // Assert
    assert.Equal(t, http.StatusCreated, w.Code)
    var resp map[string]any
    require.NoError(t, json.Unmarshal(w.Body.Bytes(), &resp))
    assert.Equal(t, "ord-1", resp["data"].(map[string]any)["orderId"])
}
```

---

## Integration Tests with Testcontainers

```go
package integration_test

import (
    "context"
    "testing"
    "github.com/testcontainers/testcontainers-go/modules/postgres"
    "github.com/stretchr/testify/require"
)

func TestOrderRepository_FindByID(t *testing.T) {
    ctx := context.Background()

    // Start Postgres container
    pgContainer, err := postgres.RunContainer(ctx,
        testcontainers.WithImage("postgres:16"),
        postgres.WithDatabase("testdb"),
        postgres.WithUsername("test"),
        postgres.WithPassword("test"),
    )
    require.NoError(t, err)
    t.Cleanup(func() { pgContainer.Terminate(ctx) })

    connStr, err := pgContainer.ConnectionString(ctx, "sslmode=disable")
    require.NoError(t, err)

    // Run migrations and seed data
    db := connectDB(connStr)
    runMigrations(db)
    seedOrder(db, "ord-1", "cust-1")

    // Test
    repo := NewOrderRepository(db)
    order, err := repo.FindByID(ctx, "ord-1")
    require.NoError(t, err)
    assert.Equal(t, "cust-1", order.CustomerID)
}
```

---

## Test Helpers

```go
// testutil/order.go — shared test builders
package testutil

func NewTestOrder(opts ...func(*domain.Order)) *domain.Order {
    o := &domain.Order{
        ID:         "ord-test",
        CustomerID: "cust-test",
        Status:     domain.StatusPending,
    }
    for _, opt := range opts {
        opt(o)
    }
    return o
}

func WithStatus(s domain.OrderStatus) func(*domain.Order) {
    return func(o *domain.Order) { o.Status = s }
}

// Usage
order := testutil.NewTestOrder(testutil.WithStatus(domain.StatusShipped))
```

---

## Benchmarks

```go
func BenchmarkCalculateDiscount(b *testing.B) {
    for i := 0; i < b.N; i++ {
        calculateDiscount(100.0, TierPremium)
    }
}
```

```bash
go test -bench=. -benchmem ./internal/domain/...
```

---

## Running Tests

```bash
# All tests
go test ./...

# With race detector (always in CI)
go test -race ./...

# With coverage
go test -cover ./...
go test -coverprofile=coverage.out ./... && go tool cover -html=coverage.out

# Integration tests only (use build tag)
go test -tags integration ./...

# Verbose output
go test -v -run TestPlaceOrder ./internal/usecase/...
```

### Build Tags for Test Separation

```go
//go:build integration

package integration_test
```

```makefile
test-unit:
    go test -race ./internal/...

test-integration:
    go test -race -tags integration ./test/integration/...
```

---

## Related
- [[../Common/Testing-Standard|Testing Standard]]
- [[Error-Handling|Golang Error Handling]]
- [[Concurrency|Golang Concurrency]]
