# Golang Concurrency

---

## Core Rules

1. **Do not communicate by sharing memory; share memory by communicating.** Prefer channels over mutexes for coordination between goroutines.
2. **Every goroutine needs an exit path.** Never start a goroutine that you cannot stop.
3. **Use `context.Context` for cancellation.** Pass `ctx` as the first argument; honor it.
4. **Race detector always on in tests:** `go test -race ./...`

---

## Goroutine Lifecycle

### Always Have a Way to Stop

```go
// Good — goroutine respects context cancellation
func (w *Worker) Start(ctx context.Context) {
    go func() {
        for {
            select {
            case <-ctx.Done():
                return
            case job := <-w.jobs:
                w.process(job)
            }
        }
    }()
}

// Bad — goroutine leaks forever
go func() {
    for job := range w.jobs {
        w.process(job)
    }
}()
```

### Wait for Goroutines to Finish

```go
var wg sync.WaitGroup
for _, item := range items {
    wg.Add(1)
    go func(item Item) {
        defer wg.Done()
        process(item)
    }(item)  // Pass item as argument — avoid closure over loop variable
}
wg.Wait()
```

---

## Context Propagation

- Accept `ctx context.Context` as the first parameter of every function that does I/O or can block.
- Do not store context in a struct; pass it explicitly.
- Respect cancellation: check `ctx.Err()` or select on `ctx.Done()` in long loops.

```go
func (s *service) process(ctx context.Context, id string) error {
    for _, step := range steps {
        if err := ctx.Err(); err != nil {
            return fmt.Errorf("process cancelled: %w", err)
        }
        if err := step.Run(ctx, id); err != nil {
            return err
        }
    }
    return nil
}
```

### Context Timeout for External Calls

```go
ctx, cancel := context.WithTimeout(ctx, 5*time.Second)
defer cancel()  // Always defer cancel to release resources

resp, err := s.httpClient.Do(req.WithContext(ctx))
```

---

## Channels

### Buffered vs. Unbuffered

| Type | Use When |
|------|----------|
| Unbuffered `make(chan T)` | Synchronous handoff; sender blocks until receiver is ready |
| Buffered `make(chan T, n)` | Decouple producer/consumer speed; `n` = known burst capacity |

```go
// Semaphore pattern — limit concurrency
sem := make(chan struct{}, maxConcurrent)
for _, item := range items {
    sem <- struct{}{}  // Acquire
    go func(item Item) {
        defer func() { <-sem }()  // Release
        process(item)
    }(item)
}
```

### Channel Ownership

- The **sender** closes the channel — never the receiver.
- Only close a channel when no more values will be sent.

```go
func generate(ctx context.Context, nums []int) <-chan int {
    out := make(chan int)
    go func() {
        defer close(out)  // Owner (sender) closes
        for _, n := range nums {
            select {
            case out <- n:
            case <-ctx.Done():
                return
            }
        }
    }()
    return out
}
```

---

## Mutexes

Use `sync.Mutex` or `sync.RWMutex` when shared state cannot be avoided.

```go
type SafeCache struct {
    mu    sync.RWMutex
    items map[string]string
}

func (c *SafeCache) Get(key string) (string, bool) {
    c.mu.RLock()
    defer c.mu.RUnlock()
    v, ok := c.items[key]
    return v, ok
}

func (c *SafeCache) Set(key, value string) {
    c.mu.Lock()
    defer c.mu.Unlock()
    c.items[key] = value
}
```

### Rules
- Lock the **smallest** critical section possible.
- Never call external functions while holding a lock.
- Use `defer mu.Unlock()` immediately after `mu.Lock()`.
- Prefer `sync.RWMutex` when reads vastly outnumber writes.

---

## `sync.Once`

For one-time initialization:

```go
type Singleton struct {
    once sync.Once
    db   *sql.DB
}

func (s *Singleton) DB() *sql.DB {
    s.once.Do(func() {
        s.db = connectDB()
    })
    return s.db
}
```

---

## Error Handling in Goroutines

Collect errors from multiple goroutines with `errgroup`:

```go
import "golang.org/x/sync/errgroup"

g, ctx := errgroup.WithContext(ctx)

for _, id := range orderIDs {
    id := id  // capture loop variable
    g.Go(func() error {
        return processOrder(ctx, id)
    })
}

if err := g.Wait(); err != nil {
    return fmt.Errorf("batch processing failed: %w", err)
}
```

---

## Common Race Conditions

```go
// Bug — closure captures loop variable by reference
for _, v := range values {
    go func() {
        fmt.Println(v)  // All goroutines may print the last value
    }()
}

// Fix — pass as argument
for _, v := range values {
    go func(v int) {
        fmt.Println(v)
    }(v)
}

// Fix (Go 1.22+) — loop variable is per-iteration
for v := range values {
    go func() {
        fmt.Println(v)
    }()
}
```

---

## Testing Concurrent Code

```bash
# Always run tests with the race detector
go test -race ./...
```

```go
// Use t.Parallel() in unit tests to surface races
func TestCacheSet(t *testing.T) {
    t.Parallel()
    cache := NewSafeCache()
    // ...
}
```

---

## Related
- [[Error-Handling|Golang Error Handling]]
- [[Testing|Golang Testing]]
