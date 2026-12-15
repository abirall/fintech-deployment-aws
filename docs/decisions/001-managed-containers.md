# Decision 1: Managed containers

[Back to the overview](../../README.md)

**Choice:** run the service on a managed container platform, AWS App Runner, instead of Kubernetes.

## Why

One small service does not need a cluster. For a small team, cluster upgrades and node patching are work that does not make payments safer.

| Option | For | Against |
|---|---|---|
| **App Runner** | Least to operate | Less control over networking and rollout |
| ECS on Fargate | More control, still no servers | Load balancer and more setup |
| EKS | Most flexible | Too much to operate for one service |

## What has changed since

AWS [closed App Runner to new customers on 30 April 2026](https://docs.aws.amazon.com/apprunner/latest/dg/apprunner-availability-change.html) and recommends ECS Express Mode. Existing customers can continue.

**Starting today, I would choose ECS on Fargate.** The container, database, network and secrets carry over. The service definition, roles and load balancing would change.
