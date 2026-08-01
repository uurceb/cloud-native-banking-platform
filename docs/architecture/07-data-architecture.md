# 07 — Data Architecture

Status: **Accepted**

## Database per service

Each service owns its data. No other service reads its tables — not for a report, not for a
one-off, not "just this once for performance".

Physically, one PostgreSQL instance per tenant with **one schema per service**, and one database
role per service that has no grants on any other schema. The isolation is enforced by the
database, not by convention, because conventions are eventually violated by someone in a hurry.

```mermaid
graph TB
    subgraph PG["PostgreSQL — tenant cell"]
        S1[schema: customer<br/>role: customer_svc]
        S2[schema: account<br/>role: account_svc]
        S3[schema: ledger<br/>role: ledger_svc]
        S4[schema: payment<br/>role: payment_svc]
        S5[schema: audit<br/>role: audit_svc · append-only grants]
    end
    C[customer-service] --> S1
    A[account-service] --> S2
    L[ledger-service] --> S3
    P[payment-service] --> S4
    AU[audit-service] --> S5
```

Why one instance rather than one per service: at tenant scale this is a meaningful cost and
operational difference (N tenants × M services of managed database instances), and schema-level
separation with distinct roles delivers the isolation property that matters. Services that
outgrow the shared instance — Ledger, typically, first — are moved to a dedicated instance
without any application change, because they never depended on co-location. Cross-schema joins
being impossible from the start is what preserves that option.

## Write model and read model

**EF Core for writes.** The write path loads an aggregate, executes domain behaviour, and saves
it. Change tracking, unit of work and relational mapping are exactly what that needs. Rich
mapping expresses value objects and encapsulated collections without leaking persistence into
the domain.

**Dapper for reads.** Queries do not need aggregates, change tracking, or the ORM's mapping
machinery. They need precise SQL and predictable performance. Reads are hand-written SQL
returning flat read DTOs.

This is CQRS at the persistence level only — same database, two access strategies suited to two
different problems. It deliberately stops short of separate read stores except where a genuine
need justifies one (reporting projections, card authorisation caches). Separate stores add
synchronisation, lag and a whole class of consistency bugs; they are adopted per case with
justification, not as a default posture. See [ADR-0012](../adr/0012-efcore-and-dapper.md).

## Migrations

**Never automatic in production.** No `Database.Migrate()` at startup, ever. Startup migration
means an unreviewed schema change executes during a rolling deploy, potentially concurrently
from several pods, with no rollback plan and no DBA awareness. In a banking system this is
disqualifying.

Instead:

```mermaid
graph LR
    DEV[Developer adds<br/>EF Core migration] --> SQL[Generate idempotent SQL script]
    SQL --> REV[Reviewed in PR<br/>like any other change]
    REV --> DEP[Applied as an explicit<br/>pipeline step, pre-deploy]
    DEP --> VER[Version recorded;<br/>rollback script kept]
```

Migrations are code-first — the model is the source of truth — but the artefact that reaches
production is a **reviewed SQL script**, produced by `dotnet ef migrations script --idempotent`.
An engineer and a DBA can read exactly what will run against the database.

**Every migration ships with a rollback.** Where a change is not reversible (dropping a column
with data), it is split into a sequence of reversible steps that are individually safe.

**Expand / contract, always.** Because deployments are rolling, old and new application code run
simultaneously against one schema. So:

1. **Expand** — add the new column, nullable, with no constraint. Old code ignores it.
2. **Migrate** — deploy code that writes both old and new; backfill existing rows.
3. **Contract** — after the new code is fully rolled out and stable, drop the old column in a
   later release.

A single migration that renames a column will break production during the rollout window. This
is not a theoretical concern; it is the most common cause of deployment incidents in systems
that do not enforce the pattern.

## The ledger's storage requirements

The ledger has stricter storage rules than any other context, enforced at the database level
because application-level enforcement is insufficient for something this important.

| Rule | Enforcement |
| --- | --- |
| Postings are append-only | Database role has `INSERT` and `SELECT` only — no `UPDATE`, no `DELETE` |
| Entries balance | Domain invariant, plus a check constraint on the persisted entry total |
| No entry into a closed period | Domain rule plus constraint against the period table |
| Corrections are new entries | Enforced structurally: there is no update path to write through |

**Balances are derived, with snapshots.** The authoritative balance is the sum of postings.
Summing millions of postings per query is not viable, so a periodic snapshot per account per
period is maintained, and current balance is `snapshot + postings since snapshot`. The snapshot
is an optimisation that can always be rebuilt from postings; postings are never derived from a
snapshot. That direction of dependency is what makes the whole thing recoverable.

**Partitioning.** Postings partition by period (monthly). Old partitions are archived to object
storage while remaining queryable. Ledger tables grow without bound by design — retention is
regulatory, measured in years, and the partitioning scheme is what keeps that operable.

## Money

Never floating point. Anywhere. `Money` is a value object of `long MinorUnits` and
`Currency Currency`. See [ADR-0009](../adr/0009-money-representation.md) for why minor units
rather than `decimal`, and how currencies with other than two decimal places are handled.

Arithmetic between different currencies is a compile-time-visible error, not a runtime surprise.
Rounding is explicit at every point where it occurs, with the rounding mode stated, because
"where did the cent go" is a real and recurring class of banking defect.

## Caching

Redis, per tenant. Rules:

- **Cache is never authoritative.** Any cached value must be reconstructible from the owning
  service. A cache flush degrades performance and nothing else.
- **Never cache a balance for a decision that moves money.** Card authorisation is the sole
  exception, made knowingly, with reconciliation — see [domain model](02-domain-model.md).
- **Keys are tenant-prefixed.** Even though Redis is per tenant, so a shared-instance
  configuration in a development environment cannot cause a cross-tenant read.
- **TTLs are always set.** An unbounded cache entry is a memory leak with a slow fuse.

## Data protection

**Encryption at rest** — full-disk or managed encryption on all stores, per-tenant keys.

**Field-level encryption** for the most sensitive data: national identifiers, full card numbers,
account credentials. Envelope encryption via Vault Transit — data keys encrypted by a per-tenant
master key that never leaves Vault. Rotating the master key does not require re-encrypting the
data.

**Tokenisation** for card numbers, so the PAN exists in exactly one place and PCI scope is
bounded to it rather than spreading across every service that handles a card.

**Crypto-shredding for deletion.** Where regulation requires deletion but immutable audit
requires retention, the resolution is to destroy the key. The record remains, provably
unreadable. This is how the ledger's append-only rule and a data-erasure obligation are
reconciled — the audit chain stays intact, and the personal data is gone.
