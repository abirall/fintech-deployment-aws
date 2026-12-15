# Runbook: bad release

[Back to the overview](../../README.md)

**Symptom:** errors, slow responses or wrong decisions soon after a deployment.

## Decide quickly

| Situation | Action |
|---|---|
| Wrong balances or decisions | Stop new payments first, then investigate |
| Errors or slow responses | Roll back now, investigate later |
| Cosmetic or logging issue | Fix in the next release |

## Roll back

1. Find the previous image digest in the release record.
2. Create a change set using that digest.
3. Check that **only the image** changes, then run it.
4. Send a test event and confirm a correct response.

Do not reverse the database migration. Migrations only add, so the previous version can run against the newer schema.

## Afterwards

1. Compare the ledger with the provider's records for the affected period.
2. Correct any wrong balance with a new, reviewed entry. Never edit history.
3. Write a short review: what happened, why tests missed it, and which test now covers it.
