# /src — Banking Services

One directory per bounded context, one deployable service each. The contexts are defined in the
[domain model](../docs/architecture/02-domain-model.md).

```
/src
├── Customer/      Party, KYC, relationships
├── Account/       Account lifecycle, holds, limits
├── Ledger/        Double-entry postings — the financial source of truth
├── Payments/      Payment lifecycle, scheme adapters
├── Cards/         Issuing, authorisation, settlement
├── Lending/       Origination, servicing, amortisation
├── Workflow/      Approvals, maker-checker
├── Notification/  Channel-agnostic delivery
├── Audit/         Immutable, hash-chained audit trail
├── Reporting/     Read models, regulatory reporting
├── Identity/      AuthZ policy, service identity
└── Migration/     Legacy adapters, CDC, reconciliation
```

Every service has the same internal structure — Domain, Application, Infrastructure, Contracts,
Api — described in the [service blueprint](../docs/architecture/03-service-blueprint.md). New
services are generated from the service template so that structure is the default rather than an
act of discipline.

## Rules

**A service never reads another service's data.** Not through a shared connection string, not
through a read replica, not "just for reporting". Cross-context access is through published
contracts only, and this is enforced by database roles as well as by architecture tests.

**Domain depends on nothing.** No EF Core, no ASP.NET, no HTTP client, no `DateTime.UtcNow`.
Architecture tests fail the build on violation.

**Contracts are public.** Anything in a `Contracts` assembly is depended upon by other contexts
and by bank SDKs, and changes under semantic versioning rules.

**Nothing bank-specific.** Ever. If a bank needs different behaviour, it is an extension point —
see [plugin architecture](../docs/architecture/05-plugin-architecture.md).

## Status

Empty. Implementation begins once the architecture baseline is accepted and the service template
exists. See [CONTRIBUTING.md](../CONTRIBUTING.md) for the order of work.
