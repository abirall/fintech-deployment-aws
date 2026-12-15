# 8. Observability

Previous: [Money under retries](07-money-under-retries.md) · [Overview](../../README.md) · Next: [Go-live gate](09-go-live-gate.md)

## The question to answer

A customer says a payment failed. Can you find that payment, and the reason, in a few minutes?

## One ID per request

Every request gets a correlation ID, taken from the caller or created on arrival. It is written to the logs and returned in the response, so the provider's retry can be matched to the platform's logs.

```json
{"msg":"event parsed","correlationId":"a1b2c3d4","eventType":"PAYMENT_CREATED"}
{"msg":"row lock acquired","correlationId":"a1b2c3d4","waitedMs":4}
{"msg":"decision computed","correlationId":"a1b2c3d4","decision":"APPROVE"}
{"msg":"response sent","correlationId":"a1b2c3d4","httpStatus":200,"durationMs":21}
```

*Made-up values, to show the format.*

Rejected signatures also log **why**: missing header, expired timestamp or mismatch. Those point to very different causes, while the caller only ever sees a plain 401.

## What to alert on

| Signal | Why it matters | Status |
|---|---|---|
| Database failover or failure | Payments may be interrupted | Topic and subscription built; one [KMS permission](../../cloudformation/README.md#known-gaps-before-production) still to add |
| Transfer held for review | A person must make a decision | Built as a tagged log; routing to a person is designed |
| Rise in signature failures | Key changed, clock drift, or an attack | Designed |
| Response time near the 5-second limit | The provider will time out and retry | Designed |
| Ledger total differs from balances | Money is wrong; treat as critical | Designed |

An alert topic with no subscriber tells nobody. Confirming that a real person receives a test alert is part of the [go-live gate](09-go-live-gate.md).

## Never logged

Card numbers, credentials, tokens and full signatures.
