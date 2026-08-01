# ADR-0007 — Transactional outbox for event publication

- **Status:** Accepted
- **Date:** 2026-08-01
- **Deciders:** Chief Software Architect
- **Related:** [event-driven architecture](../architecture/06-event-driven-architecture.md)

## Context

A service that changes state and publishes an event is writing to two systems — its database and
the message broker — with no shared transaction. A crash between the two produces one of:

- **State changed, event lost.** Downstream projections, notifications, audit and reporting
  silently diverge from reality. Nobody notices until a reconciliation weeks later.
- **Event published, state rolled back.** Downstream systems act on a payment that did not
  happen.

In a banking ledger both are unacceptable. The first is worse, because it is silent.

## Decision

Events are written to an **outbox table in the same database transaction as the state change**.
A separate processor polls the outbox and publishes to the broker, marking rows dispatched on
acknowledgement.

Polling uses `SELECT ... FOR UPDATE SKIP LOCKED` so multiple processor instances work
concurrently without contention or double-publishing.

This yields **at-least-once** delivery. Exactly-once delivery does not exist in a distributed
system. Exactly-once *effect* is achieved by making every consumer idempotent, deduplicating on
`eventId`. **Consumer idempotency is mandatory and asserted by integration tests that deliver
every event twice.**

## Alternatives considered

**Publish directly after commit.** What most systems do by default. The window between commit
and publish is small, which makes the failure rare — and rare, silent data divergence is the
worst possible property, because it is discovered long after the cause is diagnosable. Rejected.

**Two-phase commit across database and broker.** Actually solves the atomicity problem. Rejected:
requires XA support throughout, couples the availability of database and broker (a broker outage
now blocks database commits), performs poorly, and is operationally fragile. The industry moved
away from distributed transactions for good reasons.

**Event sourcing — the event store *is* the state.** Eliminates the dual-write problem entirely
by construction, and is a genuinely elegant fit for a ledger, which is already an append-only
log of immutable facts. Rejected as a platform-wide default: it imposes a substantial learning
curve, complicates ad-hoc query and reporting, and makes schema evolution harder over a
twenty-year horizon. Notably, the *ledger* is event-sourced in spirit already — postings are
immutable and balances are derived — without adopting the full pattern and its tooling
everywhere. Reconsidering event sourcing specifically for Ledger remains open.

**Change Data Capture on the service's own tables** (Debezium reading the WAL). No outbox table,
no polling. Rejected for internal publication because it couples the published event schema to
the internal table schema — exactly the coupling that the domain/integration event distinction
exists to prevent. We do use CDC against the *legacy* database during migration, where we have
no alternative and where the anti-corruption layer handles translation.

**Transactional outbox — chosen.** Solves atomicity with ordinary database transactions, no
special infrastructure, no coupling of internal schema to published contract.

## Consequences

**Easier:** state change and event publication are atomic; a broker outage does not block or
fail business operations, it just accumulates outbox rows; publication is retryable and
observable.

**Harder:** an outbox table and processor in every service that publishes. Publication latency
increases by the polling interval. The outbox table grows and needs archival. Ordering is
per-partition-key only, not global. **Every consumer must be idempotent**, and a consumer that
is not is a latent financial defect that will not show up until a redelivery happens in
production.

**Now required:** the outbox is part of the service template, so it is present by default rather
than remembered. `outbox_pending_messages` and `outbox_oldest_pending_age_seconds` are monitored
and alerted — a rising oldest-pending age is the single best early warning that downstream state
is diverging. Every consumer has an integration test that delivers the same message twice and
asserts one effect. Outbox rows are archived on a schedule.

## Revisit if

Publication latency from polling becomes a constraint — in which case, move to a
`LISTEN`/`NOTIFY` trigger or CDC on the outbox table itself, which preserves every property of
this decision while removing the polling delay. That is an implementation refinement, not a
reversal.
