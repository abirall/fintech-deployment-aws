# 4. Identity, secrets, encryption

Previous: [Network isolation](03-network-isolation.md) · [Overview](../../README.md) · Next: [Database resilience](05-database-resilience.md)

## The problem

Ask one question of any payments system: **if the application is compromised, what can the attacker reach?** If the app holds the database master password, the answer is everything.

## Two roles, two jobs

| Role | Used by | Can do |
|---|---|---|
| Access role | The platform, during deployment | Pull the container image |
| Instance role | The running application | Read its own named secrets and parameters |

Neither role can do the other's job.

## Two database credentials

| Credential | Purpose | Readable by the app |
|---|---|---|
| Master | Administration and migrations | No |
| Application | Everyday reads and writes | Yes |

Infrastructure code can create the application *secret*, but the matching *database user* must be created inside PostgreSQL. That step is easy to miss, so it is on the [go-live gate](09-go-live-gate.md).

```yaml
# The runtime policy names each secret. No wildcards, and no master credential.
- Effect: Allow
  Action: secretsmanager:GetSecretValue
  Resource:
    - !Ref ProviderApiSecret
    - !Ref AppDbCredentialsSecret
```

## Not everything is a secret

The provider signs webhooks with a private key that only it holds. The platform verifies them with the **public** key. Publishing that key would harm nothing, so it belongs in Parameter Store.

What matters is that nobody can *replace* it. An attacker who swaps the key can forge events, so write access is the thing to protect.

## Encryption

One customer-managed KMS key, with rotation enabled, covers secrets, database storage and the alert topic.

**Full template:** [application.yaml](../../cloudformation/application.yaml)
