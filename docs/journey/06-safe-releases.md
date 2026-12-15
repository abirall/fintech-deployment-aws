# 6. Safe releases

Previous: [Database resilience](05-database-resilience.md) · [Overview](../../README.md) · Next: [Money under retries](07-money-under-retries.md)

## The problem

With a tag like `latest`, the same deployment can run different code on different days. After an incident, nobody can say exactly what was running.

## The release path

This is the designed path. The digest rule, the container build and the additive migrations are built; the automated pipeline around them is the next step.

```mermaid
flowchart LR
    C[Commit] --> T[Tests and scans]
    T --> B[Build image once]
    B --> D[Record digest]
    D --> S[Deploy to sandbox]
    S --> M[Run test matrix]
    M --> A{Approval}
    A --> P[Deploy the same digest to production]
```

The image is built **once**. Production receives the same bytes that passed in the sandbox, not a rebuild.

## Enforced, not requested

The template refuses anything without a digest:

```yaml
ContainerImageUri:
  Type: String
  AllowedPattern: "^[0-9]{12}\\.dkr\\.ecr\\.[a-z0-9-]+\\.amazonaws\\.com/.+@sha256:[a-f0-9]{64}$"
  ConstraintDescription: "Must be a digest-pinned ECR image URI (@sha256:...), not a mutable tag."
```

A rule in a document can be forgotten on a Friday evening. A rule in the template cannot.

## Other safeguards

- **Multi-stage build.** Build tools stay out of the runtime image.
- **Change sets.** Infrastructure changes are previewed and reviewed before they run.
- **Additive migrations.** New tables and columns only, safe to run twice. The previous version keeps working, so rollback stays possible.
- **Fail fast.** If the database cannot be reached after several attempts, the service stops with an error. It does not start and then fail every payment.

## Rollback

Deploy the previous digest. Because migrations only add, the database does not need to move back. Steps: [bad release runbook](../runbooks/bad-release.md).

**Full template:** [application.yaml](../../cloudformation/application.yaml)
