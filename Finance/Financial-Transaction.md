# Financial Transaction Standard

---

## Core Principles

1. **Correctness over performance** — a slow correct transaction is better than a fast wrong one.
2. **Idempotency** — retrying an operation must never double-charge or double-credit.
3. **Immutability** — never update or delete a posted transaction; only create correcting entries.
4. **Full audit trail** — every state change is recorded with who, what, when, and why.
5. **Consistency** — money must be conserved; the books must always balance.

---

## Transaction Lifecycle

```
INITIATED → PENDING → PROCESSING → COMPLETED
                  ↘              ↘
                   CANCELLED      FAILED
                                  ↓
                              REVERSED (via compensating entry)
```

| Status | Meaning |
|--------|---------|
| `INITIATED` | Request received, basic validation passed |
| `PENDING` | Awaiting authorisation / funds check |
| `PROCESSING` | Submitted to payment network / core banking |
| `COMPLETED` | Settled and irrevocable |
| `FAILED` | Could not be processed (insufficient funds, rejected by network) |
| `CANCELLED` | Cancelled before processing started |
| `REVERSED` | Completed but reversed via a compensating transaction |

**Rule:** `COMPLETED` transactions are **never deleted or updated**. Corrections are made by creating a new reversing entry.

---

## Idempotency

**The most critical property in financial systems.** Network failures and retries must never result in duplicate charges or credits.

### Idempotency Key

- Client generates a unique `Idempotency-Key` (UUID v4) per operation.
- Server stores the result keyed by `(clientId, idempotencyKey)`.
- Duplicate requests with the same key return the **original response** — the operation is not re-executed.

```http
POST /v1/payments
Idempotency-Key: 550e8400-e29b-41d4-a716-446655440000
Content-Type: application/json

{
  "amount": "150.00",
  "currency": "GBP",
  "debtorAccountId": "acc-123",
  "creditorAccountId": "acc-456",
  "reference": "Invoice 1234"
}
```

### Idempotency Storage

```sql
CREATE TABLE idempotency_keys (
    id              BIGSERIAL PRIMARY KEY,
    client_id       TEXT NOT NULL,
    idempotency_key UUID NOT NULL,
    request_hash    TEXT NOT NULL,        -- hash of request body to detect changed payload
    response_status INTEGER NOT NULL,
    response_body   JSONB NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    expires_at      TIMESTAMPTZ NOT NULL, -- 24–72 hours
    UNIQUE (client_id, idempotency_key)
);
```

### Idempotency Rules

| Scenario | Behaviour |
|----------|-----------|
| Same key + same payload | Return original response, no re-processing |
| Same key + different payload | Return `422 Unprocessable Entity` |
| Key not found | Process normally, store result |
| Key found, still processing | Return `202 Accepted` with polling URL |
| Key expired | Treat as new request |

---

## Double-Entry Bookkeeping

Every financial movement must create **two entries** that net to zero — a debit and a credit.

```
Debit  (DR)  Customer Account  £150.00   ← funds leave here
Credit (CR)  Merchant Account  £150.00   ← funds arrive here
```

### Invariant

```sql
-- The sum of all entries must always equal zero
SELECT SUM(amount_cents) FROM ledger_entries;
-- Must return 0 at all times
```

### Ledger Entry Model

```sql
CREATE TABLE ledger_entries (
    id              BIGSERIAL PRIMARY KEY,
    transaction_id  UUID NOT NULL,
    account_id      UUID NOT NULL,
    entry_type      TEXT NOT NULL CHECK (entry_type IN ('DEBIT', 'CREDIT')),
    amount_cents    BIGINT NOT NULL CHECK (amount_cents > 0),
    currency        CHAR(3) NOT NULL,     -- ISO 4217
    balance_after   BIGINT NOT NULL,      -- running balance snapshot
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    posted_at       TIMESTAMPTZ,          -- NULL = pending
    description     TEXT,
    metadata        JSONB
);
```

---

## Transaction Data Model

```sql
CREATE TABLE transactions (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    idempotency_key     UUID UNIQUE,
    type                TEXT NOT NULL,        -- PAYMENT, REFUND, TRANSFER, FEE, ADJUSTMENT
    status              TEXT NOT NULL DEFAULT 'INITIATED',
    amount_cents        BIGINT NOT NULL CHECK (amount_cents > 0),
    currency            CHAR(3) NOT NULL,
    debtor_account_id   UUID NOT NULL REFERENCES accounts(id),
    creditor_account_id UUID NOT NULL REFERENCES accounts(id),
    reference           TEXT,
    description         TEXT,
    initiated_by        UUID NOT NULL,        -- user or service that initiated
    authorised_by       UUID,                 -- approver (if required)
    network_reference   TEXT,                 -- external payment network ID
    failure_reason      TEXT,
    metadata            JSONB,
    initiated_at        TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    authorised_at       TIMESTAMPTZ,
    completed_at        TIMESTAMPTZ,
    reversed_at         TIMESTAMPTZ,
    reversal_of         UUID REFERENCES transactions(id)
);

-- Append-only status history (audit trail)
CREATE TABLE transaction_status_history (
    id              BIGSERIAL PRIMARY KEY,
    transaction_id  UUID NOT NULL REFERENCES transactions(id),
    from_status     TEXT,
    to_status       TEXT NOT NULL,
    changed_by      UUID NOT NULL,
    changed_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    reason          TEXT,
    metadata        JSONB
);
```

---

## Amounts — Never Use Float

See [[Money-And-Currency|Money & Currency]] for full details.

**Always store monetary amounts as integers (smallest currency unit):**

```
£ 150.99 → 15099 pence
€ 9.99   → 999 eurocents
¥ 1500   → 1500 yen (no minor unit)
```

---

## ACID vs. Eventual Consistency

| Operation | Consistency Model | Reason |
|-----------|------------------|--------|
| Balance deduction + ledger entry | **ACID** (same DB transaction) | Cannot lose money between these two steps |
| Cross-service payment (Saga) | **Eventual** with compensating transactions | Can't do 2PC across services |
| Notification after payment | **Eventual** | Non-critical, can retry |
| Reporting / analytics | **Eventual** | Read-model, can lag |

```sql
-- ACID — always in a single database transaction
BEGIN;
  UPDATE accounts SET balance_cents = balance_cents - 15099
  WHERE id = 'debtor-account-id' AND balance_cents >= 15099;

  -- If 0 rows updated → insufficient funds, ROLLBACK
  INSERT INTO ledger_entries (transaction_id, account_id, entry_type, amount_cents, ...)
  VALUES ('txn-id', 'debtor-account-id', 'DEBIT', 15099, ...);

  INSERT INTO ledger_entries (transaction_id, account_id, entry_type, amount_cents, ...)
  VALUES ('txn-id', 'creditor-account-id', 'CREDIT', 15099, ...);

  UPDATE transactions SET status = 'COMPLETED', completed_at = NOW()
  WHERE id = 'txn-id';
COMMIT;
```

---

## Overdraft and Funds Check

Always check available balance **inside the same transaction** as the deduction to prevent race conditions.

```sql
-- Optimistic locking pattern — check and deduct atomically
UPDATE accounts
SET balance_cents = balance_cents - :amount
WHERE id = :account_id
  AND balance_cents - :amount >= :minimum_balance  -- funds check inline
  AND version = :expected_version;                  -- optimistic lock

-- If 0 rows updated: either insufficient funds or concurrent modification
```

---

## Reversal Pattern

Never delete or update a completed transaction. Create a reversal entry.

```sql
-- Original transaction: DEBIT customer £150
-- Reversal: CREDIT customer £150

INSERT INTO transactions (
    id, type, status, amount_cents, currency,
    debtor_account_id, creditor_account_id, reversal_of
) VALUES (
    gen_random_uuid(), 'REVERSAL', 'COMPLETED', 15099, 'GBP',
    'merchant-account-id',   -- swap debtor/creditor
    'customer-account-id',
    'original-transaction-id'
);
```

---

## Reconciliation

Reconciliation verifies that internal ledger balances match external sources (bank statements, payment network reports).

### Daily Reconciliation Checks

```sql
-- Internal balance vs. expected
SELECT account_id,
       SUM(CASE WHEN entry_type = 'CREDIT' THEN amount_cents ELSE -amount_cents END) AS internal_balance
FROM ledger_entries
WHERE posted_at < :reconciliation_cutoff
GROUP BY account_id;

-- Compare with external bank statement balance
-- Flag any discrepancy > 0 for investigation
```

### Reconciliation Rules

- Run at least daily; near-real-time for high-volume systems.
- Any discrepancy triggers an alert and a manual investigation ticket.
- Never auto-correct discrepancies — always investigate first.
- Keep a reconciliation audit log (what was checked, when, result, resolved by whom).

---

## Audit Trail Requirements

Every financial transaction must record:

| Field | Description |
|-------|-------------|
| Who initiated | User ID / service account |
| What was requested | Full request payload (sanitised) |
| What was authorised | Authoriser ID + timestamp |
| What happened | Status transitions with timestamps |
| External references | Payment network reference, bank reference |
| IP address | Originating IP of the initiating request |
| Device fingerprint | For consumer-facing flows |

Audit logs are **append-only**, **immutable**, and retained for a minimum of **7 years** (varies by jurisdiction).

---

## ISO 20022

ISO 20022 is the international standard for financial messaging (SWIFT, SEPA, faster payments).

### Common Message Types

| Message | Code | Purpose |
|---------|------|---------|
| Credit Transfer Initiation | `pain.001` | Initiate a payment |
| Payment Status Report | `pain.002` | Status of a payment |
| Direct Debit Initiation | `pain.008` | Initiate a direct debit |
| Bank-to-Customer Statement | `camt.053` | End-of-day account statement |
| Bank-to-Customer Notification | `camt.054` | Real-time transaction notification |
| Payment Return | `pacs.004` | Return of a payment |
| FI Credit Transfer | `pacs.008` | Interbank credit transfer |

### Key ISO 20022 Fields

| Field | Description | Example |
|-------|-------------|---------|
| `InstrId` | Instruction ID (unique per instruction) | `INSTR-20241115-001` |
| `EndToEndId` | End-to-end reference (preserved through the chain) | `E2E-20241115-001` |
| `TxId` | Transaction ID assigned by the clearing system | `CLRG-20241115-001` |
| `UETR` | Unique End-to-End Transaction Reference (UUID) | `550e8400-e29b-41d4-a716-446655440000` |

---

## Fraud Detection Patterns

| Pattern | Detection Signal |
|---------|-----------------|
| Velocity check | More than N transactions per minute from same account |
| Amount anomaly | Transaction amount far exceeds historical average |
| Geographic anomaly | Transaction from new country, especially card-not-present |
| Device fingerprint mismatch | New device for high-value transaction |
| Odd hours | High-value transaction at 3am local time |
| Beneficiary risk | First-time payee + high value |
| Round amount | Exact round-number amounts (testing pattern) |

Flag suspicious transactions for step-up authentication or manual review rather than auto-declining where possible.

---

## PCI DSS Basics

For systems handling payment card data:

| Requirement | Rule |
|-------------|------|
| Never store CVV/CVC | Cannot be stored after authorisation |
| Store PAN (card number) only if required | Mask display: `**** **** **** 1234`; store encrypted |
| Tokenise | Replace PAN with a token from a PCI-compliant vault (Stripe, Braintree, Adyen) |
| Scope minimisation | Minimise which systems touch card data |
| Network segmentation | Isolate card-data environment from the rest |
| Encryption at rest | AES-256 for stored card data |
| Key management | Separate encryption keys from encrypted data |

**Recommended:** Use a payment gateway (Stripe, Adyen, Braintree) and never handle raw card data yourself. Scope your PCI DSS compliance to SAQ A (redirect model) rather than SAQ D (full processing).

---

## Related
- [[coding-standard/Finance/Open-Banking|Open Banking Standard]]
- [[Money-And-Currency|Money & Currency Handling]]
- [[../Security/Secure-API|Secure API Design]]
- [[../Security/Authentication-Patterns|Authentication Patterns — OAuth2]]
- [[../Architecture/DDD-Tactical-Design|DDD Tactical Design — Value Objects]]
