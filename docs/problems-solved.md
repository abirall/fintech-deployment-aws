# Problems solved

[Back to the overview](../README.md)

A payments platform is only as safe as the application and the infrastructure together. **Infrastructure** items are the DevOps work. **Application** items are controls in the backend that operations depends on, so a DevOps engineer has to understand them too.

## Infrastructure

| Problem | Risk | Solution | Details |
|---|---|---|---|
| App runtime could read the database master credential | One app flaw exposes full database control | Separate application credential; master kept for administration | [04](journey/04-identity-secrets-encryption.md) |
| One role for both pulling images and running the app | More access than either job needs | Two roles with different trust policies | [04](journey/04-identity-secrets-encryption.md) |
| Public verification key handled as a secret | Confuses what is sensitive | Moved to Parameter Store as plain configuration | [04](journey/04-identity-secrets-encryption.md) |
| Outbound traffic open by default | A compromised container can reach anything | Only PostgreSQL and HTTPS allowed out | [03](journey/03-network-isolation.md) |
| Two security groups that refer to each other | The stack cannot be created | Rules defined as separate resources | [03](journey/03-network-isolation.md) |
| Mutable image tags | What runs can change without a release | Digest required by the template | [06](journey/06-safe-releases.md) |
| Single database instance | One zone failure stops payments | Multi-AZ cluster in three zones | [05](journey/05-database-resilience.md) |
| Database could be deleted with its stack | Permanent loss of financial records | Deletion protection and a retain policy | [05](journey/05-database-resilience.md) |
| Nobody told when the database fails over | Slow, confused incident response | Failover and failure events sent to SNS | [08](journey/08-observability.md) |

## Application

| Problem | Risk | Control | Details |
|---|---|---|---|
| The same event delivered many times | Customer credited or charged twice | Unique keys and row locks | [07](journey/07-money-under-retries.md) |
| Two payments checking one balance together | The same funds spent twice | Balance row locked before it is read | [07](journey/07-money-under-retries.md) |
| An old event arriving after a newer one | A settled payment moves backwards | Only allowed state changes are applied | [07](journey/07-money-under-retries.md) |
| Service starting without a database | Looks healthy but fails every payment | Retries, then stops with an error | [06](journey/06-safe-releases.md) |
| Logs that cannot be joined together | Hours lost per investigation | Correlation ID for each request | [08](journey/08-observability.md) |
