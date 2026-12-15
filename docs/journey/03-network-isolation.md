# 3. Network isolation

Previous: [Sandbox first](02-sandbox-first.md) · [Overview](../../README.md) · Next: [Identity, secrets, encryption](04-identity-secrets-encryption.md)

## The problem

A default VPC gives every subnet a route to the internet, and a default security group allows all outbound traffic. Neither is acceptable around a database of balances.

## What changed

- **A dedicated VPC** with private subnets in three availability zones. They have no direct route from the internet.
- **One way into the database:** port 5432, from the service's security group only.
- **Two ways out of the service:** PostgreSQL, and HTTPS through a NAT gateway. Nothing else.

## The circular dependency

The service must be allowed out to the database, and the database must allow the service in. Written inline, each security group needs the other to exist first, and CloudFormation cannot create either.

The fix is to create the groups first, then attach the rules between them as separate resources:

```yaml
DbSecurityGroupIngressFromAppRunner:
  Type: AWS::EC2::SecurityGroupIngress
  Properties:
    GroupId: !Ref DbSecurityGroup
    IpProtocol: tcp
    FromPort: 5432
    ToPort: 5432
    SourceSecurityGroupId: !Ref AppRunnerSecurityGroup
    Description: "Postgres from App Runner connector"
```

## Trade-off

A single NAT gateway is cheaper, but outbound traffic then depends on one zone. That is fine for a sandbox. For production I would run one per zone, because the service needs outbound access to reach the provider.

**Full template:** [network.yaml](../../cloudformation/network.yaml). The security groups are in [application.yaml](../../cloudformation/application.yaml).
