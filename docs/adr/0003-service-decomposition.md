# ADR-0003 — Service decomposition by bounded context

- **Status:** Accepted
- **Date:** 2026-08-01
- **Deciders:** Chief Software Architect
- **Related:** [ADR-0008](0008-double-entry-ledger.md), [domain model](../architecture/02-domain-model.md)

## Context

Service boundaries determine database boundaries, team ownership, deployment units, failure
domains and — critically for this platform — the unit of strangler-fig migration. They are the
most expensive structural decision to reverse.

Two failure modes bound the decision. Services that are too large recreate a monolith with
network calls inside it. Services that are too small produce a distributed system where every
business operation is a fan-out of chatty calls, and where a single logical change requires
coordinated deployment of six components.

## Decision

**One service per bounded context.** The contexts are enumerated in the
[domain model](../architecture/02-domain-model.md), and each owns its own database schema with
its own database role.

No service reads another service's data store. Cross-context communication is through published
contracts — asynchronously by default, synchronously only where justified in a design document.

We do **not** further decompose a context into smaller services at the outset. Splitting happens
only when a specific, evidenced pressure justifies it: a materially different scaling profile, a
different availability requirement, or a genuinely separate team ownership boundary.

## Alternatives considered

**Modular monolith, single deployable.** Simplest operationally, transactional across contexts,
no network failure modes. Genuinely attractive, and rejected for two specific reasons rather
than fashion. First, it defeats the migration model: strangler-fig cutover works by routing a
*capability* to the platform, and that requires capabilities to be independently deployable and
routable. Second, banks require differentiated availability — card authorisation and regulatory
reporting do not get the same operational treatment, and one deployable cannot express that.

**Fine-grained services** (separate services for payment initiation, validation, execution,
settlement). Rejected: these share the payment aggregate's lifecycle and invariants. Splitting
them puts a single consistency boundary across four network hops, and the transaction that must
hold across them is exactly the transaction we cannot have. This is how distributed monoliths
are built.

**Service per bounded context — chosen.** The context boundary is where the model, the language
and the invariants genuinely change, which makes it the boundary where a network hop is
tolerable and independent evolution is meaningful.

## Consequences

**Easier:** independent deployment, scaling and availability per capability; strangler cutover
per capability; clear team ownership; a failure contained to one context.

**Harder — and these are substantial:**

*No distributed transactions.* An operation spanning contexts cannot be atomic. Sagas with
explicit compensation are required, and compensation logic is where subtle financial bugs live.
See [event-driven architecture](../architecture/06-event-driven-architecture.md).

*No cross-context joins.* A query needing data from three contexts is three calls or a
maintained projection. Reporting in particular becomes an event-driven projection problem rather
than a SQL problem.

*Eventual consistency is now a domain concern*, surfaced honestly in the API rather than hidden.
See [API design](../architecture/08-api-design.md).

*Operational surface multiplies* — per service, per tenant, per environment.

**Now required:** every cross-context read path must be a projection or an explicit synchronous
dependency with a documented justification; every multi-context write must be a saga with tested
compensation; architecture tests must prevent any service referencing another's persistence
assembly.

## Revisit if

A context proves to have two genuinely distinct scaling or availability profiles under real
production load — split it then, with evidence. Or if two contexts turn out to be so chatty and
so co-dependent that the boundary was drawn in the wrong place — merge them, and record what the
correct boundary turned out to be.
