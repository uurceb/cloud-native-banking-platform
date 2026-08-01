# Feature Documentation Checklist

Every feature ships with its documentation. This is the list, with a note on what each item is
actually for — because an item whose purpose is unclear gets filled in mechanically, and a
mechanically filled template is worse than none.

Not every feature needs every item at full depth. A new notification template does not need a
deployment diagram. Use judgement, and record explicitly when something is deliberately omitted
rather than leaving a reviewer to wonder whether it was forgotten.

## Design — before implementation

- [ ] **RFC**, if the change is architectural. See [RFC process](../rfc/README.md).
- [ ] **ADR**, if a decision was made that would be expensive to reverse. The RFC produces it.
- [ ] **Architecture note** — where this fits, which contexts it touches, what it changes.

## Model and contract

- [ ] **Domain model** — aggregates, entities, value objects, invariants. Name the invariants
      explicitly: they become the unit tests, and an invariant nobody wrote down is one nobody
      tests.
- [ ] **Ubiquitous language** — any new term added to the [glossary](../glossary.md). Banking
      terms are precise, and an undefined term becomes two conflicting implementations.
- [ ] **API contract** — OpenAPI, written and reviewed *before* implementation.
      See [API design](../architecture/08-api-design.md).
- [ ] **Event contracts** — any integration events published or consumed, with versions. These
      are public contracts, not internal detail.

## Diagrams

- [ ] **Sequence diagram** for the primary flow, **including the failure paths.** A sequence
      diagram showing only the happy path documents the easy half.
- [ ] **C4 view** at whichever level the change is visible — container if it adds a deployable,
      component if it changes a service's internals.
- [ ] **State diagram**, if anything has a lifecycle. Payments, accounts, loans and cards all do.

## Data

- [ ] **Schema changes**, with the migration and its rollback.
- [ ] **Expand/contract sequence**, if a column or table changes shape. A single-step rename
      breaks production during a rolling deploy — see
      [data architecture](../architecture/07-data-architecture.md).
- [ ] **Retention and archival**, if new data is stored. Banking retention is regulatory and
      measured in years; deciding it later means deciding it under pressure.

## Platform obligations

These four are what keep the platform a platform. Reviewers should check them specifically.

- [ ] **Multi-tenancy** — confirmed tenant-scoped, with no path that can execute without a
      resolved tenant context.
- [ ] **Extensibility** — if any part of this is something a bank might reasonably want to do
      differently, it is an extension point, not a platform behaviour. See
      [plugin architecture](../architecture/05-plugin-architecture.md).
- [ ] **Feature flag** — how this is switched on, per tenant, and how it is switched off in a
      hurry.
- [ ] **Migration impact** — how this behaves for a bank mid-strangler, where legacy may still be
      authoritative. See [migration strategy](../architecture/11-migration-strategy.md).

## Security

- [ ] **Authorisation** — which permissions and policies apply, at the resource.
- [ ] **Sensitive data** — what is stored, how it is protected, what must never be logged.
- [ ] **Audit events** — what is recorded. If this touches money or personal data, something is
      recorded.
- [ ] **Threat consideration** — what an attacker would try against this specific feature.

## Operations

- [ ] **Deployment impact** — new services, new dependencies, configuration, ordering constraints.
- [ ] **Metrics** — including a business metric, not only technical ones. Business metrics detect
      incidents first. See [observability](../architecture/10-observability.md).
- [ ] **Alerts** — on symptoms customers experience, not on causes.
- [ ] **Runbook** for each new alert. See the [template](../operations/runbook-template.md).
- [ ] **Failure behaviour** — what happens when each dependency is unavailable, stated
      deliberately rather than discovered.

## Tests

Per the [testing strategy](../architecture/13-testing-strategy.md):

- [ ] Unit tests for every domain invariant.
- [ ] Integration tests against real infrastructure.
- [ ] **Duplicate-delivery test for every consumer.** Idempotency is asserted, never assumed.
- [ ] Contract tests for anything published.
- [ ] Architecture tests still pass.
- [ ] Performance tests, if on the payment or authorisation path.
- [ ] Security tests: authorisation enforced, cross-tenant access denied.

## Review

- [ ] Documentation reviewed in the same pull request as the code.
- [ ] Architecture documents updated where this changes them.
- [ ] ADR index updated, if an ADR was added.
- [ ] Glossary updated, if terms were added.

---

**The one question worth asking at the end:** could a bank we have never met use this feature
without asking us to change platform code? If not, it is not finished — it is a bank-specific
behaviour wearing a platform feature's clothes.
