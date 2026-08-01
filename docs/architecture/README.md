# Architecture Overview

Status: **Accepted** · Last reviewed: 2026-08-01

This document states the principles and constraints every other design in this repository must
satisfy. It is deliberately short. The detail lives in the numbered documents that follow it;
this is the thing to re-read when a design decision feels ambiguous.

## What this platform is

A banking modernization platform. Not a banking application.

The distinction matters constantly. A banking application solves one bank's problem. A platform
solves the *shape* of the problem for every bank, and lets each one fill in its specifics without
touching the platform. Every design in this repository is judged against that: does it work for
a bank we have not met yet?

## The governing constraint: incremental modernization

Banks cannot stop. A core banking migration that requires a weekend cutover and a rollback plan
nobody believes is how modernization programmes fail — and they fail expensively, publicly, and
sometimes fatally for the executives who sponsored them.

So the platform is built to run *alongside* a legacy core indefinitely, taking over one
capability at a time, with every step reversible. This is not an optional migration mode bolted
on at the end. It shapes the architecture:

- Every context must be able to source its truth from legacy, from the platform, or from both
  while they are compared.
- Every capability must be routable per-customer-segment, so cutover can start with 1% of
  traffic.
- Reconciliation between platform and legacy is a first-class component, not a script.
- Nothing may assume the platform is authoritative.

See [migration strategy](11-migration-strategy.md) and
[ADR-0010](../adr/0010-strangler-fig-migration.md).

## Principles

These are ordered. When two conflict, the higher one wins.

**1. Correctness of money is absolute.** A payment that is lost, duplicated, or mis-posted is
not a bug to be prioritised — it is a regulatory incident. Double-entry invariants, idempotency
and audit immutability are never traded for performance or convenience.

**2. Platform first, bank second.** No bank-specific code paths, branches or forks. Banks extend
through configuration, features, policy, workflow and plugins. See the
[plugin architecture](05-plugin-architecture.md).

**3. Isolation over efficiency.** Tenants share the codebase and container images, and nothing
else. No shared customer database, no shared broker, no shared cache. This costs money and
operational effort, and it is correct anyway — see [ADR-0005](../adr/0005-tenant-isolation-model.md).

**4. Explicit boundaries.** A bounded context owns its data and is reached only through its
published contract. No service reads another service's tables. Ever.

**5. Design for twenty years.** Prefer boring, well-understood technology. Prefer explicit code
over clever code. Assume every person who wrote this will be gone and the system will still be
processing payments.

**6. Documented or it does not exist.** An undocumented decision will be reversed by accident.

## Constraints we accept

Honest statements of what this architecture costs. A reader who does not know these will
misjudge later decisions.

| Constraint | Consequence we accept |
| --- | --- |
| Cell-per-tenant isolation | High infrastructure cost and N clusters to operate. Mitigated by GitOps and full automation, not by weakening isolation. |
| Database per service | No cross-service joins, no distributed transactions. We pay for this with sagas, outboxes and eventual consistency in exchange for independent evolution. |
| Eventual consistency between contexts | Read models can lag. UI and API contracts must express this honestly rather than pretending otherwise. |
| Plugins are bank-authored code | A plugin can be slow, wrong, or hostile. The platform must survive all three — see the plugin execution model, [ADR-0006](../adr/0006-plugin-execution-model.md). |
| Running alongside legacy | Dual sources of truth during migration, and reconciliation as permanent operational work until cutover completes. |
| Regulatory audit requirements | Immutable, tamper-evident audit of everything, with retention measured in years. Storage cost and write amplification are accepted. |

## Architectural styles in use, and where

Naming the style is less useful than naming where it applies:

- **Domain-Driven Design** — bounded contexts define service boundaries and team ownership.
  Tactical patterns (aggregates, value objects) apply inside the core banking contexts, where
  invariants are rich. They are *not* forced onto simple CRUD contexts like Notification
  templates; that would be ceremony without benefit.
- **Hexagonal / Clean Architecture** — inside every service, without exception, because it is
  what keeps infrastructure churn from reaching domain logic over a twenty-year life. See the
  [service blueprint](03-service-blueprint.md).
- **Event-Driven Architecture** — *between* contexts. Within a context, a direct call is
  simpler and correct; events between contexts buy the decoupling that lets contexts evolve
  and lets migration run dual-path. See [event-driven architecture](06-event-driven-architecture.md).
- **API First** — the contract is designed and reviewed before implementation, because banks
  and their integrators depend on it and it long outlives any implementation.
- **Cloud Native / 12 Factor / Kubernetes Native / GitOps** — the operational model. Config from
  environment and Vault, stateless processes, declarative deployment, git as the source of
  deployment truth.
- **Zero Trust** — no implicit trust from network position. mTLS between services, token-based
  identity on every hop, policy evaluated at the resource. See
  [security architecture](09-security-architecture.md).

## What we deliberately do not do

- **No big-bang migration.** Not offered, not supported, not designed for.
- **No shared customer data across tenants.** No multi-tenant table with a `TenantId` column
  for customer data.
- **No bank-specific forks or branches.** The moment one exists, the platform has failed.
- **No distributed transactions / 2PC.** Sagas and compensation instead.
- **No floating-point money.** Anywhere. See [ADR-0009](../adr/0009-money-representation.md).
- **No automatic schema migration in production.** Migrations are explicit, reviewed,
  reversible, and run as a deliberate step. See [data architecture](07-data-architecture.md).
- **No mutable audit trail.** Append-only and tamper-evident.

## Reading order

[System context](01-system-context.md) → [domain model](02-domain-model.md) →
[service blueprint](03-service-blueprint.md) → then whichever of multi-tenancy, plugins, events,
data, API, security, observability, migration, deployment and testing is relevant to your work.
