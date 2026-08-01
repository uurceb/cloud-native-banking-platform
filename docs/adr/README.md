# Architecture Decision Records

An ADR records a decision that was hard to make and would be expensive to reverse — along with
the context that made it correct and the options that were rejected.

The purpose is not documentation for its own sake. It is to answer, five years from now, when
someone proposes the obvious-looking change: *why isn't it done that way already?* Without a
record, that question is answered by guessing, and the guess is usually "no reason" — which is
how architectures get relitigated badly.

## Rules

**An accepted ADR is immutable.** It is not edited to reflect new thinking. If the decision
changes, write a new ADR that supersedes it and update the old one's status to point at the
replacement. The history of the reasoning is the valuable part; overwriting it destroys exactly
what the record is for.

**Record the alternatives.** An ADR that describes only what was chosen is half an ADR. The
reader needs to know what was rejected and under which assumptions, because the assumptions are
what change.

**Record the consequences honestly**, including the bad ones. An ADR listing only benefits is
advocacy, not a decision record, and it will mislead the person who has to live with the
tradeoff.

## When one is required

Anything a future maintainer would be surprised to find was decided in a pull request: a new
bounded context or service, a new extension point, a change to a published contract, a new
datastore or infrastructure component, or any change to the tenancy, security, or migration
model.

If you are unsure, write one. See [CONTRIBUTING.md](../../CONTRIBUTING.md).

## Index

| # | Decision | Status |
| --- | --- | --- |
| [0001](0001-record-architecture-decisions.md) | Record architecture decisions | Accepted |
| [0002](0002-monorepo-strategy.md) | Monorepo | Accepted |
| [0003](0003-service-decomposition.md) | Service decomposition by bounded context | Accepted |
| [0004](0004-hexagonal-clean-architecture.md) | Hexagonal + Clean Architecture in every service | Accepted |
| [0005](0005-tenant-isolation-model.md) | Cell-per-tenant isolation | Accepted |
| [0006](0006-plugin-execution-model.md) | Tiered plugin execution model | Accepted |
| [0007](0007-transactional-outbox.md) | Transactional outbox for event publication | Accepted |
| [0008](0008-double-entry-ledger.md) | Double-entry ledger as source of financial truth | Accepted |
| [0009](0009-money-representation.md) | Money as integer minor units | Accepted |
| [0010](0010-strangler-fig-migration.md) | Strangler fig migration; no big bang | Accepted |
| [0011](0011-identity-with-keycloak.md) | Keycloak for identity, realm per tenant | Accepted |
| [0012](0012-efcore-and-dapper.md) | EF Core for writes, Dapper for reads | Accepted |
| [0013](0013-yarp-edge-gateway.md) | YARP as edge gateway and strangler control point | Accepted |
| [0014](0014-opentelemetry.md) | OpenTelemetry for all telemetry | Accepted |
| [0015](0015-gitops-with-argocd.md) | GitOps with ArgoCD | Accepted |
| [0016](0016-api-idempotency-and-versioning.md) | Mandatory idempotency and URL versioning | Accepted |

Template: [0000-template.md](0000-template.md).
