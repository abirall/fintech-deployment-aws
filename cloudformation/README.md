# CloudFormation templates

[Back to the overview](../README.md)

These are the two templates behind this case study. Client and partner names are replaced with neutral ones. The resources and settings are unchanged.

| Order | Template | Creates |
|---|---|---|
| 1 | [network.yaml](network.yaml) | VPC, one public and three private subnets, NAT gateway, route tables |
| 2 | [application.yaml](application.yaml) | App Runner service, PostgreSQL Multi-AZ DB cluster, security groups, IAM roles, KMS key, secrets, parameters, SNS alerts |

Why there are two: [Decision 4](../docs/decisions/004-two-infrastructure-stacks.md).

## Where to look first

| In `application.yaml` | What it does | Story |
|---|---|---|
| `ContainerImageUri` | Rejects any image that is not pinned by digest | [Safe releases](../docs/journey/06-safe-releases.md) |
| `AppRunnerInstanceRole` | Lets the running app read its own secrets, but not the database master password | [Identity and secrets](../docs/journey/04-identity-secrets-encryption.md) |
| `DbSecurityGroupIngressFromAppRunner` | The only way into the database | [Network isolation](../docs/journey/03-network-isolation.md) |
| `PaymentsDbCluster` | One writer and two readers, encrypted, protected from deletion | [Database resilience](../docs/journey/05-database-resilience.md) |

## Deployment order

Deploy the network, then pass its outputs to the application stack:

```bash
aws cloudformation deploy \
  --stack-name payments-network \
  --template-file network.yaml

aws cloudformation deploy \
  --stack-name payments-application \
  --template-file application.yaml \
  --capabilities CAPABILITY_IAM \
  --parameter-overrides \
    VpcId=<VpcId> \
    PrivateSubnetAId=<PrivateSubnetAId> \
    PrivateSubnetBId=<PrivateSubnetBId> \
    PrivateSubnetCId=<PrivateSubnetCId> \
    ContainerImageUri=<digest-pinned image URI> \
    ProviderWebhookPublicKey=<public key on one line>
```

These create billable resources, including a three-node database cluster and a NAT gateway.

## Known gaps before production

- **Failover alerts need one more permission.** The SNS topic uses a customer-managed KMS key, and the key policy does not yet let `events.rds.amazonaws.com` use it. Without that, RDS events cannot reach the topic. The topic also needs a subscriber.
- **Some names are fixed to `production`.** Secret paths, parameter paths and the cluster name must use `EnvironmentName` before a sandbox can share the same AWS account.
- **There is one NAT gateway.** Production should have one per zone.
- **Two secrets start as placeholders.** The provider API key must be replaced, and the application's database user must be created with the generated password.
