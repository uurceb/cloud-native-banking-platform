# /sdk — Public SDKs

What banks and their developers compile against. Everything here is a **public contract** with
semantic versioning and a deprecation policy measured in quarters.

```
/sdk
├── Platform.Plugin.Abstractions/   Extension point interfaces and context types
├── Platform.Plugin.Testing/        Contract tests banks run in their own CI
└── Platform.Developer.Sdk/         Typed API client for integrations
```

## Two packages, kept separate

**`Platform.Plugin.Abstractions`** — the extension point interfaces, the context objects passed
to them, and the result types. No implementation, and no dependencies beyond the base class
library. A bank writing a fraud plugin should not acquire an HTTP client stack, a JSON library,
or anything else it did not ask for.

**`Platform.Developer.Sdk`** — the client for consuming platform APIs: typed clients,
authentication, retry, automatic idempotency key management, pagination, webhook signature
verification. Used for integrations and embedded finance.

A bank writing a plugin and a bank integrating over HTTP have different needs and should not
share a dependency graph.

## Stability obligations

This is the part of the codebase where a careless change breaks other people's production
systems.

- **Semantic versioning, strictly.** A breaking change is a major version, without exception.
- **Breaking changes ship alongside**, not instead: `ITransferValidatorV2` next to
  `ITransferValidator`, with the older marked obsolete.
- **Deprecation windows are quarters, not weeks.** Banks cannot re-integrate on short notice.
- **Contract tests ship in `Platform.Plugin.Testing`** so a bank runs them in its own CI. An
  incompatible plugin then fails in the bank's pipeline rather than in the bank's production
  cell — which is the entire point.

## Adding an extension point

Adding one is an architectural change requiring an ADR
([plugin architecture](../docs/architecture/05-plugin-architecture.md)). Every extension point is
a permanent public contract: easy to add, effectively impossible to remove once banks depend on
it.

Each must declare its execution tier and — required, with no default — what happens when a plugin
times out, throws, or is unavailable. The right answer differs: a fraud evaluator that is down
should probably fail closed; a notification channel that is down should certainly fail open.

## Status

Empty. See [CONTRIBUTING.md](../CONTRIBUTING.md).
