# Runbook: database failover

[Back to the overview](../../README.md)

**Symptom:** an SNS failover alert, a short rise in errors, or connection failures.

## During the event

1. Confirm the failover in the RDS event log. Do not start a second one.
2. Check that the cluster has a writer and its status is available.
3. Check that the service reconnects. The cluster endpoint stays the same.
4. If errors continue after the writer is available, restart the service to clear old connections.

## Afterwards

1. Check that the provider retried the failed webhooks and that they arrived.
2. Compare the ledger with the provider's records for that window.
3. Record the times: alert, writer available, first successful payment.

## Planned test

Run this before go-live and then on a schedule, outside production.

1. Scale the sandbox to the production shape and send steady test traffic.
2. Trigger a failover:

   ```bash
   aws rds failover-db-cluster --db-cluster-identifier <sandbox-cluster>
   ```

3. Measure the time from the first error to the first success.
4. Confirm that every event sent was applied exactly once.
