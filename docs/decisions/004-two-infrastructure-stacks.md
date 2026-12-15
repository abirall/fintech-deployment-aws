# Decision 4: Two infrastructure stacks

[Back to the overview](../../README.md)

**Choice:** keep the network in one CloudFormation stack and the application and database in another.

## Why

They change at different speeds. The network rarely changes, and a mistake there affects everything. The service changes often.

Separate stacks mean a routine release cannot touch routing, and reviewers see only what is relevant.

## Consequences

- The network is deployed first, and its outputs become inputs to the second stack.
- Outputs are passed as parameters, which is explicit but manual. A pipeline should do it, to avoid copying mistakes.
- The database sits in the faster-changing stack, so it carries deletion protection and a retain policy. With a fresh start I would give it a third stack.

**Templates:** [network.yaml](../../cloudformation/network.yaml) · [application.yaml](../../cloudformation/application.yaml)
