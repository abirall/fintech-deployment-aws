# Runbook: webhook signature failures

[Back to the overview](../../README.md)

**Symptom:** webhooks rejected with 401. Payments may be declined or delayed.

**Do not** turn off signature checks to restore service. Anyone could then send a fake deposit.

## Find the cause

Look at the logged reason:

| Reason | Likely cause | Action |
|---|---|---|
| Mismatch on every event | Wrong or rotated public key | Compare the configured key with the provider dashboard |
| Mismatch on some events | Two keys in use, or unknown senders | Check source addresses and provider notices |
| Timestamp too old | Slow delivery or old replays | Check the event age and the provider status page |
| Timestamp in the future | Clock difference | Confirm with the provider |
| Missing header | Wrong URL or not the provider | Check the webhook configuration |
| Missing raw body | The body was parsed before verification | Check the latest release; consider rollback |

## Fix and confirm

1. Correct the cause. If the key changed, update the parameter and redeploy.
2. Send a test event from the provider dashboard and confirm it is accepted.
3. Ask the provider to resend failed events. Duplicates are safe.
4. Compare the provider's event list with the ledger for the affected period.
