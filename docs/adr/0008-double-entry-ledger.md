# ADR-0008 — Double-entry ledger as the source of financial truth

- **Status:** Accepted
- **Date:** 2026-08-01
- **Deciders:** Chief Software Architect, Finance
- **Related:** [domain model](../architecture/02-domain-model.md), [data architecture](../architecture/07-data-architecture.md)

## Context

Every financial movement in the platform must be recorded in a way that is complete, balanced,
auditable and impossible to alter after the fact. Regulators, auditors and the bank's own finance
function all depend on this, and their requirements are not negotiable.

The naive model — a `Balance` column on an account, updated on each transaction — is what most
non-banking systems do. It is fast, obvious, and unacceptable here: it retains no history of how
the balance was reached, an update can be lost or double-applied, there is no structural
guarantee that money created in one place was destroyed in another, and a corrupted balance is
unrecoverable because nothing records the truth it was derived from.

## Decision

A **double-entry ledger** is the sole source of financial truth.

- Every financial event is a **journal entry** comprising two or more **postings**.
- Within an entry, debits equal credits, per currency. **Always.** There is no configuration to
  relax this and no administrative override.
- Postings are **append-only**: no update, no delete. Enforced by the database role, which holds
  `INSERT` and `SELECT` grants only.
- A correction is a **new compensating entry** referencing the original. Nothing is ever edited.
- **Balances are derived** from postings, with periodic snapshots as an optimisation. Snapshots
  are always rebuildable from postings; postings are never derived from snapshots.
- Entries into a closed accounting period are rejected.

The `JournalEntry` aggregate cannot be constructed unbalanced — an unbalanced entry is
*unrepresentable*, not merely invalid.

Ledger is a bounded context separate from Accounts. The reasoning is in the
[domain model](../architecture/02-domain-model.md): not every ledger account has a customer, and
posting rules change for different reasons and at different rates than product rules.

## Alternatives considered

**Mutable balance column.** Fast and simple. No history, no structural conservation guarantee,
unrecoverable when wrong. Rejected — it fails the fundamental requirement.

**Single-entry transaction log.** Records every movement immutably, which is a large improvement.
Rejected because it provides no *conservation* guarantee: nothing structurally prevents money
appearing from nowhere. Double-entry's value is precisely that an error shows up as an imbalance
rather than as a plausible-looking number.

**Event sourcing with the ledger as event store.** Very close to what double-entry already is,
and philosophically attractive. Rejected as a framing because double-entry is a five-hundred-year
-old domain model that auditors, regulators and accountants already understand and can inspect
directly. Adopting event-sourcing terminology and tooling on top of it adds an abstraction between
the domain and the people who must audit it, for no gain in the properties we need.

**Buy an existing ledger product.** Reasonable for some builds. Rejected here because the ledger
is the platform's core differentiator, must integrate with the strangler migration in ways a
product will not anticipate, and must run isolated per tenant under our own operational model.

## Consequences

**Easier:** complete, immutable financial history; structural guarantee that money is conserved;
audit and regulatory reporting fall out of the model rather than being reconstructed; a corrupted
snapshot is repaired by recomputation; reconciliation against legacy has an unambiguous basis.

**Harder:** more storage — every movement is at least two rows, retained for years. Balance
queries need the snapshot mechanism to be viable. Engineers unfamiliar with accounting need to
learn debits and credits, and the direction convention is a persistent source of early confusion.
Corrections are more work than an update, deliberately.

**Now required:** the `INSERT`/`SELECT`-only database role, verified by a security test that
attempts an update and expects failure. A balance snapshot mechanism with a rebuild path.
Partitioning of postings by period with archival, since the table grows without bound by design.
A `ledger_balance_check_failures_total` metric that must remain zero, alerting as a critical
incident if it ever does not. Property-based tests asserting conservation across arbitrary
posting sequences.

## Revisit if

Nothing about double-entry itself. The *implementation* may be revisited under load — the
snapshot strategy, the partitioning scheme, or a dedicated database instance for Ledger — none of
which touch the model.
