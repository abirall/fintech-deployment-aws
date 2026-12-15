# 9. Go-live gate

Previous: [Observability](08-observability.md) · [Overview](../../README.md)

Production opens when every item has evidence attached: a test run, a log or a signed approval. "It should be fine" is not evidence.

This is the reusable checklist. The boxes are empty on purpose, because they are completed for each release.

## Security

- [ ] Runtime role cannot read the master credential (tested by trying)
- [ ] Application database user exists with only the rights it needs
- [ ] Database connections use TLS and verify the certificate
- [ ] Production keys are new, never reused from the sandbox
- [ ] Image and infrastructure scans match the exact version being released

## Payments

- [ ] Every row of the [sandbox test matrix](02-sandbox-first.md#the-test-matrix) passes
- [ ] Signature verification works with events sent by the provider itself
- [ ] Balances match the ledger after the full test run
- [ ] Behaviour after a timeout is agreed with the provider

## Resilience

- [ ] Failover tested and timed
- [ ] Backup restored into a separate database and timed
- [ ] Rollback to the previous digest rehearsed
- [ ] Outbound traffic survives the loss of one zone

## Operations

- [ ] A named person received a test alert
- [ ] [Runbooks](../runbooks/) followed by someone who did not write them
- [ ] A way to stop new payments quickly, tested

## Business

- [ ] Compliance approval recorded
- [ ] Provider confirms the account is enabled for production
- [ ] Go or no-go decision signed by the owner

## The first day

Start with a small limit and a few known customers. Reconcile against the provider at the end of the day, then raise the limit.
