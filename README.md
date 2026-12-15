![Fintech Payments Platform: a DevOps case study by Abir Al Zubayer](assets/cover.svg)

# The same payment arrives twice. The money must move once.

A customer taps their card. The payment provider asks our platform: *approve or decline?* We have **5 seconds** to answer.

Then the network drops, and the provider asks again. If we get that wrong, the customer pays twice.

This is the story of how I designed the AWS infrastructure for that platform, and the problems I had to solve on the way.

**Role:** DevOps and cloud engineer · **Industry:** Fintech · **Client:** confidential

## How it works

```mermaid
flowchart LR
    P[Payment provider] -->|1. Approve this?| A[App on AWS]
    A -->|2. Check and update balance| D[(Private database)]
    D --> A
    A -->|3. Yes or no| P
    D -.->|copies in two more zones| R[(Two readers)]
```

The app is the only thing that can reach the database. Every secret is encrypted. If one data centre zone fails, another copy of the database is ready to take over.

[See the full architecture →](docs/architecture.md)

## Five "what if" questions

**What if the same payment arrives twice?**
The database locks the customer's balance and remembers each event, so the money moves once. [How →](docs/journey/07-money-under-retries.md)

**What if someone breaks into the app?**
They can't read the database master password. The app has its own, separate login. [How →](docs/journey/04-identity-secrets-encryption.md)

**What if a data centre zone goes down?**
The database runs in three zones: one writer and two readers. [How →](docs/journey/05-database-resilience.md)

**What if a release goes wrong?**
Every release is locked to one exact image, so we know what is running and can go back to the last good one. [How →](docs/journey/06-safe-releases.md)

**What if we only *think* it's ready?**
Nothing goes live on a feeling. Every item on the checklist needs proof. [How →](docs/journey/09-go-live-gate.md)

[See every problem and its solution →](docs/problems-solved.md)

## The sandbox: break it before customers do

The sandbox is a copy of the payment flow with no real money in it. I planned nine tests for it. Only one is a normal, successful payment. The other eight check what happens when something goes wrong: too little balance, repeated events, fake signatures, a database that stops answering.

[See the sandbox plan →](docs/journey/02-sandbox-first.md)

## Follow the journey

1. [Understand the system](docs/journey/01-understand-the-system.md)
2. [Build the sandbox first](docs/journey/02-sandbox-first.md)
3. [Close the network](docs/journey/03-network-isolation.md)
4. [Protect the secrets](docs/journey/04-identity-secrets-encryption.md)
5. [Make the database survive failure](docs/journey/05-database-resilience.md)
6. [Make releases safe](docs/journey/06-safe-releases.md)
7. [Keep the money right](docs/journey/07-money-under-retries.md)
8. [See what is happening](docs/journey/08-observability.md)
9. [Decide when to go live](docs/journey/09-go-live-gate.md)

**Short on time?** Read steps 2, 4 and 7.

## Look inside

| | |
|---|---|
| **The real templates** | [CloudFormation guide](cloudformation/README.md) · [network.yaml](cloudformation/network.yaml) · [application.yaml](cloudformation/application.yaml) |
| **Why I chose it** | [Managed containers](docs/decisions/001-managed-containers.md) · [Database cluster](docs/decisions/002-multi-az-database-cluster.md) · [PostgreSQL for duplicates](docs/decisions/003-postgresql-for-idempotency.md) · [Two stacks](docs/decisions/004-two-infrastructure-stacks.md) |
| **What to do when it breaks** | [Signature failures](docs/runbooks/webhook-signature-failures.md) · [Database failover](docs/runbooks/database-failover.md) · [Bad release](docs/runbooks/bad-release.md) |

**Built with:** AWS · CloudFormation · Docker · PostgreSQL · cfn-lint · Checkov

## What is done, and what is not

The platform is designed to production standards. I don't claim that it handles live customer payments.

| | |
|---|---|
| ✅ **Built** | The AWS templates, checked with cfn-lint. An earlier version passed a Checkov security scan: 49 passed, 0 failed. |
| ✅ **Tested** | Automated tests for repeated, simultaneous and out-of-order payments. |
| 📝 **Planned** | The sandbox tests and the go-live checks, plus a few [known gaps](cloudformation/README.md#known-gaps-before-production) in the templates. |
| ⏳ **Not measured** | Failover time, restore time and heavy traffic. They need a running system, so I give no numbers. |

> **Privacy:** client and partner names are removed from the templates and documents. The application code and account details are not included.

## About me

I'm **Abir Al Zubayer**, a DevOps and cloud engineer in Bangladesh. Building something that can't afford to fail? [Let's talk](mailto:abiralzubayer0@gmail.com).

[Website](https://alzubayer.com) · [LinkedIn](https://www.linkedin.com/in/abir-al-zubayer/) · [Medium](https://medium.com/@abirall) · [YouTube](https://www.youtube.com/@AbirDevOps)
