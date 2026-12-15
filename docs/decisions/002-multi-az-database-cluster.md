# Decision 2: Multi-AZ database cluster

[Back to the overview](../../README.md)

**Choice:** an RDS for PostgreSQL Multi-AZ cluster, with one writer and two readers in three zones.

## Why

Balances need strong consistency and a standby that is always ready.

| Option | For | Against |
|---|---|---|
| Single instance | Cheapest | One failure stops payments |
| Multi-AZ instance | Simple failover | The standby cannot serve reads |
| **Multi-AZ cluster** | Two readable standbys in separate zones | Fewer instance classes, higher cost |
| Aurora | Fast failover, flexible storage | Different storage engine and pricing |

## Consequences

- Three zones must exist in the network before the database is created.
- It costs more than one instance. The sandbox uses a smaller setup except during resilience tests.
- Balance decisions always use the writer. A reader can be slightly behind, which is not acceptable when approving a payment.
