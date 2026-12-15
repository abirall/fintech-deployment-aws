# Decision 3: PostgreSQL for idempotency

[Back to the overview](../../README.md)

**Choice:** detect duplicates with unique keys and row locks in PostgreSQL, not in Redis or memory.

## Why

The duplicate check and the balance change must succeed or fail together. In one database they share a transaction. In two systems, a crash between them can lose a payment or repeat it.

| Option | Main drawback |
|---|---|
| Application memory | Lost on restart, not shared between containers |
| Redis | Cannot commit together with the balance |
| **PostgreSQL** | Payments for the same customer wait for each other |

## Consequences

- Waiting happens per balance, so different customers do not block each other.
- Transactions must be short. No network calls while a lock is held.
- The database must be highly available, which supports [decision 2](002-multi-az-database-cluster.md).
