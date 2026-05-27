# Money & Currency Handling

---

## The Golden Rule

> **Never use `float` or `double` for monetary amounts.**

Floating-point arithmetic is binary and cannot represent most decimal fractions exactly.

```java
// Demonstration of the problem
System.out.println(0.1 + 0.2);          // 0.30000000000000004
System.out.println(1.03 - 0.42);        // 0.6100000000000001
System.out.println(10.00 * 3);          // 30.000000000000004 (sometimes)
```

A rounding error of `0.000000000000004` compounded across millions of transactions causes material financial loss and regulatory issues.

---

## Correct Approaches

### Option 1 — Store as Integer (Minor Currency Units) ✓ Recommended

Represent amounts as integers in the **smallest unit of the currency** (pence, cents, fils, etc.).

```
£ 150.99  →  15099  (pence)
€ 9.99    →  999    (eurocents)
¥ 1500    →  1500   (yen — no minor unit, scale = 0)
KWD 1.234 →  1234   (fils — 3 decimal places)
```

**Advantages:** No floating-point. Simple integer arithmetic. Easy to store in SQL `BIGINT`.

```sql
-- Database column
amount_cents BIGINT NOT NULL CHECK (amount_cents >= 0)

-- Always store currency alongside the amount
currency     CHAR(3) NOT NULL   -- ISO 4217 code
```

### Option 2 — Use `BigDecimal` (Java) ✓

```java
// Always construct from String, never from double
BigDecimal amount = new BigDecimal("150.99");   // Correct
BigDecimal bad    = new BigDecimal(150.99);     // WRONG — inherits float imprecision

// Arithmetic — always specify scale and rounding mode
BigDecimal total = price.multiply(new BigDecimal(quantity));
BigDecimal taxAmount = total.multiply(taxRate)
    .setScale(2, RoundingMode.HALF_EVEN);   // Banker's rounding
```

### Option 3 — Use `decimal.Decimal` (Go) ✓

```go
import "github.com/shopspring/decimal"

price := decimal.NewFromString("150.99")   // Correct
qty   := decimal.NewFromInt(3)
total := price.Mul(qty)                    // exact: 452.97

// Never use float64
bad := decimal.NewFromFloat(150.99)        // may introduce imprecision
```

### Option 4 — Use `Decimal` type (Python, C#, SQL) ✓

```python
from decimal import Decimal, ROUND_HALF_EVEN

price = Decimal("150.99")
tax_rate = Decimal("0.20")
tax = (price * tax_rate).quantize(Decimal("0.01"), rounding=ROUND_HALF_EVEN)
```

---

## Rounding

**Always specify the rounding mode explicitly.** Never rely on language defaults.

| Mode | Description | Use When |
|------|-------------|----------|
| `HALF_EVEN` (Banker's rounding) | Round 0.5 toward the nearest even digit | Financial calculations — minimises cumulative bias |
| `HALF_UP` | Round 0.5 up (common in everyday use) | Displaying amounts to users |
| `FLOOR` | Always round down | Charging a customer (never overcharge) |
| `CEILING` | Always round up | Collecting tax, fees |

```java
// Java
amount.setScale(2, RoundingMode.HALF_EVEN);

// Always round at the END of a calculation, not in intermediate steps
BigDecimal subtotal = price.multiply(quantity);   // exact
BigDecimal tax = subtotal.multiply(taxRate);       // exact
BigDecimal total = subtotal.add(tax)
    .setScale(2, RoundingMode.HALF_EVEN);          // round once at the end
```

---

## Currency — ISO 4217

Always use **ISO 4217** three-letter currency codes. Never use symbols (`£`, `$`, `€`) as identifiers.

### Currency Minor Unit (Decimal Places)

| Currency | Code | Minor Unit (Scale) | Example |
|----------|------|-------------------|---------|
| British Pound | GBP | 2 | 150.99 |
| Euro | EUR | 2 | 150.99 |
| US Dollar | USD | 2 | 150.99 |
| Japanese Yen | JPY | 0 | 1500 |
| Kuwaiti Dinar | KWD | 3 | 1.234 |
| Bahraini Dinar | BHD | 3 | 1.234 |
| Omani Rial | OMR | 3 | 1.234 |
| Tunisian Dinar | TND | 3 | 1.234 |
| Chilean Peso | CLP | 0 | 1500 |
| Bitcoin | XBT | 8 | 0.00000001 |

**Always look up the minor unit from ISO 4217 — don't assume 2.**

---

## Money Value Object

Model money as a Value Object pairing amount + currency — never pass them separately.

### Java

```java
public final class Money implements Comparable<Money> {
    private final BigDecimal amount;
    private final Currency currency;

    public static Money of(String amount, String currencyCode) {
        return new Money(
            new BigDecimal(amount),        // String constructor only
            Currency.getInstance(currencyCode)
        );
    }

    public static Money ofMinorUnits(long minorUnits, String currencyCode) {
        Currency currency = Currency.getInstance(currencyCode);
        BigDecimal scale = BigDecimal.TEN.pow(currency.getDefaultFractionDigits());
        return new Money(BigDecimal.valueOf(minorUnits).divide(scale), currency);
    }

    public Money add(Money other) {
        assertSameCurrency(other);
        return new Money(this.amount.add(other.amount), this.currency);
    }

    public Money subtract(Money other) {
        assertSameCurrency(other);
        return new Money(this.amount.subtract(other.amount), this.currency);
    }

    public Money multiply(BigDecimal factor) {
        return new Money(
            this.amount.multiply(factor).setScale(currency.getDefaultFractionDigits(), RoundingMode.HALF_EVEN),
            this.currency
        );
    }

    public boolean isPositive()  { return amount.compareTo(BigDecimal.ZERO) > 0; }
    public boolean isZero()      { return amount.compareTo(BigDecimal.ZERO) == 0; }
    public boolean isNegative()  { return amount.compareTo(BigDecimal.ZERO) < 0; }

    public long toMinorUnits() {
        return amount.movePointRight(currency.getDefaultFractionDigits()).longValueExact();
    }

    private void assertSameCurrency(Money other) {
        if (!this.currency.equals(other.currency))
            throw new CurrencyMismatchException(this.currency, other.currency);
    }

    @Override
    public boolean equals(Object o) {
        if (!(o instanceof Money m)) return false;
        return amount.compareTo(m.amount) == 0 && currency.equals(m.currency);
    }
}
```

### Go

```go
type Money struct {
    amount   decimal.Decimal
    currency Currency
}

func NewMoney(amount decimal.Decimal, currency Currency) (Money, error) {
    if amount.IsNegative() {
        return Money{}, errors.New("money amount cannot be negative")
    }
    return Money{amount: amount, currency: currency}, nil
}

func (m Money) Add(other Money) (Money, error) {
    if m.currency != other.currency {
        return Money{}, fmt.Errorf("currency mismatch: %s vs %s", m.currency, other.currency)
    }
    return Money{amount: m.amount.Add(other.amount), currency: m.currency}, nil
}

func (m Money) ToMinorUnits() int64 {
    scale := m.currency.MinorUnit()
    return m.amount.Shift(int32(scale)).IntPart()
}

func (m Money) IsZero()     bool { return m.amount.IsZero() }
func (m Money) IsPositive() bool { return m.amount.IsPositive() }
```

---

## Multi-Currency

### Storing Multi-Currency Amounts

Always store the original amount **and** currency together. Never convert and lose the original.

```sql
CREATE TABLE transactions (
    amount_cents    BIGINT NOT NULL,
    currency        CHAR(3) NOT NULL,
    -- Optional: store settlement amount separately
    settlement_amount_cents BIGINT,
    settlement_currency     CHAR(3)
);
```

### Currency Conversion

- Store the **exchange rate** used at the time of conversion (for audit and reconciliation).
- Exchange rates come from a reliable source (ECB, open exchange rates, your bank's rate feed).
- Never convert and discard the original currency — keep both.

```sql
CREATE TABLE currency_conversions (
    id              BIGSERIAL PRIMARY KEY,
    transaction_id  UUID NOT NULL,
    from_currency   CHAR(3) NOT NULL,
    to_currency     CHAR(3) NOT NULL,
    from_amount     BIGINT NOT NULL,
    to_amount       BIGINT NOT NULL,
    exchange_rate   NUMERIC(20, 10) NOT NULL,  -- high precision for rates
    rate_source     TEXT NOT NULL,
    converted_at    TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

---

## JSON Representation

There are two accepted patterns — pick one and stick to it across your entire API.

### Option A — String (Recommended)

```json
{
  "amount": "150.99",
  "currency": "GBP"
}
```

Advantages: no float parsing, exact representation, human-readable.

### Option B — Minor Units Integer

```json
{
  "amountMinorUnits": 15099,
  "currency": "GBP",
  "currencyScale": 2
}
```

Advantages: no string-to-decimal parsing, unambiguous.

**Never use a JSON `number` (float) for monetary amounts:**

```json
{ "amount": 150.99 }   // WRONG — may become 150.98999999999999 in some parsers
```

---

## Displaying Money

```java
// Java — use NumberFormat with explicit locale and currency
NumberFormat formatter = NumberFormat.getCurrencyInstance(Locale.UK);
formatter.setCurrency(Currency.getInstance("GBP"));
String display = formatter.format(new BigDecimal("1234567.89"));
// → "£1,234,567.89"

// For APIs: return raw amount + currency, let the client format for locale
{
  "amount": "1234567.89",
  "currency": "GBP"
}
```

---

## Related
- [[Financial-Transaction|Financial Transaction Standard]]
- [[coding-standard/Finance/Open-Banking|Open Banking Standard]]
- [[../Architecture/DDD-Tactical-Design|DDD Tactical Design — Value Objects]]
