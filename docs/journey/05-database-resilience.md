# 5. Database resilience

Previous: [Identity, secrets, encryption](04-identity-secrets-encryption.md) · [Overview](../../README.md) · Next: [Safe releases](06-safe-releases.md)

## The problem

The database is the record of who has what. Losing it for an hour stops payments. Losing its data may be impossible to repair.

## What changed

| Control | Protects against |
|---|---|
| One writer and two readers in three zones | A zone or instance failure |
| Automated backups kept for 7 days | Bad data or a bad migration |
| Deletion protection | Someone deleting the database directly |
| Retain policy on the stack | Someone deleting the stack |
| Encrypted storage | Exposure of the underlying disks |
| Enhanced monitoring and Performance Insights | Slow queries nobody can explain |

Two separate deletion controls are deliberate. One guards the database, the other guards the stack that owns it.

## Details that are easy to miss

An RDS Multi-AZ **cluster** is not the same as a Multi-AZ **instance**, and it is not Aurora:

- It supports only certain instance classes. The usual choice for an instance deployment can be rejected for a cluster.
- It creates its own readers. You do not define instances separately.
- The design does not use IAM database authentication with this cluster type. A scanner flags that, so the exception is recorded beside the resource with its reason.

A documented exception is better than a silent one. The next engineer sees the reason, not just a skipped check.

## Not proven yet

Failover time depends on the workload, and on how quickly the application reconnects. I will quote a number after measuring it. The test is in the [failover runbook](../runbooks/database-failover.md).

**Full template:** [application.yaml](../../cloudformation/application.yaml)
