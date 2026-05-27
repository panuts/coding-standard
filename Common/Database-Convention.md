# Database Convention

---

## Naming

### Tables

- Plural, `snake_case`.
- Represent what the rows are.

```sql
-- Good
orders
order_items
payment_methods
user_profiles

-- Bad
Order
orderItems
tbl_orders
```

### Columns

- `snake_case`.
- Boolean columns: prefix with `is_`, `has_`, `can_`.
- Timestamp columns: suffix with `_at`.
- ID columns: `id` (primary), `<table_singular>_id` (foreign key).

```sql
id              BIGSERIAL PRIMARY KEY
order_id        BIGINT REFERENCES orders(id)
customer_id     BIGINT
is_active       BOOLEAN
has_invoice     BOOLEAN
created_at      TIMESTAMPTZ
updated_at      TIMESTAMPTZ
deleted_at      TIMESTAMPTZ    -- soft delete
```

### Indexes

```sql
idx_<table>_<column(s)>

idx_orders_customer_id
idx_orders_status_created_at
idx_users_email
```

### Constraints

```sql
pk_<table>           -- primary key
fk_<table>_<ref>     -- foreign key
uq_<table>_<col>     -- unique
chk_<table>_<col>    -- check constraint

pk_orders
fk_order_items_order_id
uq_users_email
chk_orders_total_positive
```

### Stored Procedures / Functions

- `snake_case`, verb prefix.

```sql
fn_calculate_order_total
sp_archive_old_orders
```

---

## Primary Keys

- Use `BIGSERIAL` / `BIGINT GENERATED ALWAYS AS IDENTITY` (PostgreSQL) for internal IDs.
- Expose **UUIDs** (v4 or v7) as the public-facing identifier — never expose sequential integer IDs in APIs (enumeration risk).
- Consider UUID v7 (time-ordered) for better index locality.

```sql
CREATE TABLE orders (
    id          BIGSERIAL PRIMARY KEY,
    public_id   UUID NOT NULL DEFAULT gen_random_uuid() UNIQUE,
    ...
);
```

---

## Timestamps

Every table must have:

```sql
created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
```

- Always store in **UTC** (`TIMESTAMPTZ`).
- Set `updated_at` via a trigger or ORM hook — never rely on application code alone.

```sql
CREATE TRIGGER set_updated_at
BEFORE UPDATE ON orders
FOR EACH ROW EXECUTE FUNCTION trigger_set_timestamp();
```

---

## Soft Delete

Prefer soft delete (mark as deleted, keep the row) over hard delete for auditable entities.

```sql
deleted_at  TIMESTAMPTZ    -- NULL = active, timestamp = deleted
deleted_by  BIGINT         -- who deleted it
```

Application queries must filter `WHERE deleted_at IS NULL` by default.

Use a view or ORM global scope to enforce this automatically.

```sql
CREATE VIEW active_orders AS
SELECT * FROM orders WHERE deleted_at IS NULL;
```

---

## Migrations

- Use a migration tool: **Flyway** (Java), **golang-migrate**, **Liquibase**, or **Alembic** (Python).
- Migrations are **versioned, sequential, and irreversible** (append-only).
- Every migration has an `up` and a `down` script.
- Never edit an already-applied migration — write a new one.
- Migrations run automatically in CI before integration tests.

### File Naming

```
V<version>__<description>.sql          # Flyway
<version>_<description>.up.sql         # golang-migrate
<version>_<description>.down.sql

001_create_orders.up.sql
001_create_orders.down.sql
002_add_discount_column_to_orders.up.sql
```

### Migration Rules

- Each migration must be **transactional** where the DB supports it.
- Avoid long-running locks: use `ADD COLUMN ... DEFAULT NULL` (not `NOT NULL` with a default on large tables).
- For large tables, add column + backfill + add constraint in separate migrations.
- Test the `down` migration in CI.

### Zero-Downtime Migration Pattern

```sql
-- Step 1: Add nullable column (non-blocking)
ALTER TABLE orders ADD COLUMN new_field TEXT;

-- Step 2: Backfill in batches (separate migration or background job)
UPDATE orders SET new_field = 'default' WHERE id BETWEEN 1 AND 10000;

-- Step 3: Add NOT NULL constraint (after backfill is complete)
ALTER TABLE orders ALTER COLUMN new_field SET NOT NULL;
```

---

## Indexing Guidelines

- Index every foreign key column.
- Index columns used in `WHERE` clauses in frequent queries.
- Use **partial indexes** for selective queries.
- Use **composite indexes** — column order matters (most selective first, or query-order first).
- Avoid over-indexing: each index slows down writes.
- Monitor `pg_stat_user_indexes` for unused indexes.

```sql
-- Partial index — only index active orders
CREATE INDEX idx_orders_customer_active
ON orders (customer_id)
WHERE deleted_at IS NULL;

-- Composite index
CREATE INDEX idx_orders_status_created
ON orders (status, created_at DESC);
```

---

## Query Guidelines

- Never `SELECT *` — list only needed columns.
- Always paginate large result sets — never `LIMIT` without an `OFFSET` guard or cursor.
- Use `EXPLAIN ANALYZE` before shipping queries that touch large tables.
- Avoid N+1 queries — use JOINs or batch loading.
- Keep transactions short — don't hold a transaction open during user-facing waits.
- Use `READ COMMITTED` isolation level unless you specifically need stronger guarantees.

---

## Connection Pooling

- Use a connection pool: **PgBouncer** (external), **HikariCP** (Java), `pgxpool` (Go).
- Pool size ≈ `(number of CPU cores × 2) + effective_spindle_count` per Postgres guidance.
- Set connection timeouts and max lifetime to prevent stale connections.

---

## Related
- [[Environment-And-Config|Environment & Config]]
- [[../Java/Clean-Architecture-Repo-Structure|Java Clean Architecture]]
- [[../Golang/Clean-Architecture-Repo-Structure|Golang Clean Architecture]]
