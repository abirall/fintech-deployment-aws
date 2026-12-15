# 2. Sandbox first

Previous: [Understand the system](01-understand-the-system.md) · [Overview](../../README.md) · Next: [Network isolation](03-network-isolation.md)

## The idea

A sandbox is a full copy of the payment flow where no real money moves. The provider sends test events, signed with test keys, to a separate environment.

Its main purpose is not to show that a payment works. It is to **make payments fail on purpose** and confirm the balance is still right.

```mermaid
flowchart LR
    L[Local: containers and fake events] --> S[Sandbox: provider test events]
    S --> G{Go-live gate}
    G -->|every check has evidence| P[Production: real money]
    G -->|something is missing| S
```

## The rules

| Rule | Reason |
|---|---|
| Separate credentials, database and webhook URL | A sandbox mistake can never reach a real balance |
| Same templates as production, different parameters | Testing a different architecture proves nothing |
| No real customer data | The sandbox is easier to access, so it must hold nothing sensitive |
| Smaller machines, and stopped outside working hours | It should cost little when nobody uses it |
| Failover tests run at production shape | A single small database cannot prove failover |

The last two rules pull against each other. The answer is to keep the sandbox small day to day and scale it up for a planned resilience test.

## The test matrix

| Scenario | Expected result |
|---|---|
| Valid payment with enough balance | Approved, and the balance drops once |
| Not enough balance | Declined, and the balance does not change |
| Same event sent many times at once | One balance change, the same answer every time |
| Older event after a newer one | Ignored and logged |
| Payment reversed | Funds returned exactly once |
| Changed body or wrong key | Rejected with 401, nothing written |
| Expired timestamp | Rejected with 401 |
| Database unavailable | Error returned so the provider retries; nothing half-written |
| Provider and ledger totals differ | Reported for investigation |

## What I learned

The happy path is one row out of nine. Most of the engineering in payments is in the other eight.
