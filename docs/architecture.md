# Architecture

[Back to the overview](../README.md)

## The building blocks

| Part | Service | Why it is there |
|---|---|---|
| Entry point | Managed container service (App Runner) | HTTPS endpoint, health checks and scaling without servers to patch |
| Database | RDS for PostgreSQL, Multi-AZ cluster | Holds balances and events; designed to survive the loss of one zone |
| Secrets | Secrets Manager | API key and database credentials, encrypted and access-controlled |
| Configuration | Parameter Store | Values that are not secret, such as the webhook public key |
| Encryption | KMS, customer-managed key | One rotating key for secrets, the database and alerts |
| Alerts | SNS and RDS events | Tells a person when the database fails over |
| Logs | CloudWatch | Structured logs with a correlation ID |

## Network

```mermaid
flowchart TB
    I((Internet)) -->|HTTPS| S[Container service]
    S --> VC[VPC connector]
    subgraph VPC
        subgraph PUB[Public subnet]
            NAT[NAT gateway]
        end
        subgraph PRIV[Private subnets in three zones]
            VC
            DB[(PostgreSQL cluster)]
        end
        VC -->|port 5432 only| DB
        VC -->|port 443 only| NAT
    end
    NAT --> AWSAPI[Provider API and AWS services]
```

The database has no public address. Its security group accepts one port from one source: the service's connector.

## One payment, step by step

```mermaid
sequenceDiagram
    participant P as Provider
    participant S as Service
    participant D as PostgreSQL
    P->>S: Signed payment request
    S->>S: Check signature and timestamp
    S->>D: Begin, lock the transaction row
    alt Already decided
        D-->>S: Stored decision
    else First time
        S->>D: Lock the balance and compare
        S->>D: Save the decision and reserve the funds
    end
    S->>D: Commit
    S-->>P: Approve or decline
```

The decision and the balance change commit together. If anything fails in between, neither is saved.

## Trust boundaries

1. **Internet to service.** Nothing is trusted until the signature is valid for the exact bytes received. Old timestamps are rejected to limit replay.
2. **Service to database.** A private path and a limited database user.
3. **Service to secrets.** The runtime role can read only the items it needs, listed by name.
4. **Engineer to production.** Changes go through a reviewed change set, not the console.
