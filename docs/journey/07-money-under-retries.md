# 7. Money under retries

Previous: [Safe releases](06-safe-releases.md) · [Overview](../../README.md) · Next: [Observability](08-observability.md)

These controls live in the application. They are included because they decide what operations can safely do, such as replaying an event or restarting mid-request.

## Why events repeat

If the provider does not receive an answer, it cannot know whether the event was processed. So it sends it again. Retrying is correct behaviour, and the platform has to be ready for it.

## Problem 1: the same event twice

Checking "have I seen this?" and then writing is not enough. Two copies arriving together can both see "no".

The database decides instead. A unique key on the event means only one insert can succeed, and the balance changes in the same transaction:

```sql
INSERT INTO settlements (provider, event_id, amount_minor)
VALUES ($1, $2, $3)
ON CONFLICT DO NOTHING;
-- No row inserted: it is a duplicate, so return the stored result.
```

## Problem 2: two payments, one balance

A customer has 100. Two payments of 80 arrive together. If both read 100, both are approved.

Locking the balance row makes the second payment wait and then read 20:

```sql
SELECT available_minor FROM balances
WHERE customer_id = $1 AND currency = $2
FOR UPDATE;
```

A constraint that balances cannot go below zero is the last line of defence.

## Problem 3: events out of order

```mermaid
stateDiagram-v2
    [*] --> PENDING
    PENDING --> APPROVED
    PENDING --> DECLINED
    PENDING --> SETTLED
    PENDING --> REVERSED
    APPROVED --> SETTLED
    APPROVED --> REVERSED
    SETTLED --> REVERSED
    DECLINED --> [*]
    REVERSED --> [*]
```

Only these moves are allowed. A late "approved" for a settled payment is logged and ignored.

## Problem 4: money that cannot be moved

Sometimes the provider reports a withdrawal the balance cannot cover. Forcing a negative balance hides the problem, and dropping the event loses it. The transfer is **held for review** and raises a critical alert, so a person decides.

## Whole numbers only

Amounts are handled as integers in the smallest unit, such as cents. Decimal rounding errors are small, but a ledger has to balance exactly.

## How it is tested

The tests send identical requests at the same moment to a real PostgreSQL database and check for one decision and one balance change. A mock database would pass without proving anything, because it has no real locks.
