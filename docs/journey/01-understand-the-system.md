# 1. Understand the system

[Overview](../../README.md) · Next: [Sandbox first](02-sandbox-first.md)

## The situation

The project already had code, infrastructure templates and an architecture diagram. The diagram showed where the platform was going. It did not show what existed.

In fintech that gap is dangerous. If someone believes a control is in place and it is not, nobody is watching that risk.

## What I did

I compared three sources and treated the code as the final word:

1. **Intent:** the architecture document.
2. **Reality:** source code, database migrations and infrastructure templates.
3. **Claims:** README files, changelogs and scan reports.

Each component then got one label:

| Label | Meaning |
|---|---|
| Built | It exists in code and I can point to the file |
| Tested | An automated test covers it |
| Designed | It is written down but needs a live environment |
| Missing | It is in the diagram only |

## What I learned

- **Reports go stale.** A clean security scan describes the template that was scanned, not the one you have today. Check which version a report covers before quoting it.
- **Follow the money first.** Tracing one payment from webhook to balance explained more than reading folders in order.
- **Write down what you do not know.** Open questions about the provider belong on a list to resolve in the sandbox, not in assumptions hidden in code.
