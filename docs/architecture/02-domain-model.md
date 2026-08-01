# 02 — Domain Model and Bounded Contexts

Status: **Accepted** · C4 Level 3 for the core contexts

Bounded contexts are the primary structural decision in this platform. They determine service
boundaries, database boundaries, team ownership and the unit of strangler-fig migration. Getting
them wrong is expensive to correct later, so the reasoning is recorded here in full.

## Context map

```mermaid
graph TB
    subgraph CORE["Core Domain — where the bank's value is"]
        LEDGER[Ledger]
        PAYMENTS[Payments]
        ACCOUNTS[Accounts]
    end

    subgraph SUPPORTING["Supporting Domain"]
        CUSTOMER[Customer / Party]
        CARDS[Cards]
        LENDING[Lending]
        WORKFLOW[Workflow]
        MIGRATION[Migration]
    end

    subgraph GENERIC["Generic Domain — buy or commodity"]
        IDENTITY[Identity & Access]
        NOTIFICATION[Notification]
        AUDIT[Audit]
        REPORTING[Reporting]
    end

    PAYMENTS -->|posts to| LEDGER
    ACCOUNTS -->|balances from| LEDGER
    CARDS -->|authorises against| ACCOUNTS
    CARDS -->|posts to| LEDGER
    LENDING -->|disburses via| PAYMENTS
    LENDING -->|posts to| LEDGER
    PAYMENTS -->|owner check| ACCOUNTS
    ACCOUNTS -->|owned by| CUSTOMER
    PAYMENTS -->|approval| WORKFLOW
    LENDING -->|approval| WORKFLOW

    CORE -.->|events| AUDIT
    CORE -.->|events| NOTIFICATION
    CORE -.->|events| REPORTING
    MIGRATION -.->|ACL, CDC, reconciliation| CORE
```

Relationship types matter as much as the arrows. Ledger is a **published language** — everything
posts to it through one stable contract and it conforms to nobody. Migration is an
**anti-corruption layer** in both directions. Audit, Notification and Reporting are pure
**downstream consumers**, subscribing to events and never being called synchronously by a core
context — that is what keeps a reporting outage from stopping payments.

## Why Ledger is a separate context from Accounts

This is the least obvious boundary and the most important one, so it is justified explicitly.

The intuitive model puts a balance on the account. It is wrong for a banking core, for three
reasons:

1. **Not every ledger account is a customer account.** Suspense, nostro, fee income, interest
   accrual, settlement and clearing accounts have no customer and no product, but must
   participate in the same balanced double-entry system.
2. **Postings and account lifecycle change for different reasons and at different rates.**
   Accounts change when products change — quarterly, driven by the bank. Postings happen
   thousands of times a second and their correctness rules come from accounting, not product.
3. **The ledger is the strongest audit surface in the bank.** Isolating it means its invariants
   (debits equal credits, append-only, no deletions) are enforced in one place with one owner,
   rather than being a property everyone must remember to preserve.

The cost is that "show me my balance" crosses a context boundary. We accept it, and mitigate it
with a balance read model in Accounts, fed by ledger events, with the ledger remaining
authoritative for any operation that depends on exactness. See
[ADR-0008](../adr/0008-double-entry-ledger.md).

## Context catalogue

### Ledger — core

**Owns:** ledger accounts, postings, journal entries, balance snapshots, accounting periods.

**Invariants** — these are absolute, enforced in the domain, and covered by tests that fail the
build:
- Every journal entry balances: sum of debits equals sum of credits, per currency.
- Postings are append-only. No update, no delete, no exceptions, no admin override.
- A correction is a new compensating entry that references the original.
- An entry in a closed accounting period is rejected.

**Aggregates:** `JournalEntry` (the consistency boundary — a whole balanced entry commits or
none of it does), `LedgerAccount`.

```mermaid
classDiagram
    class JournalEntry {
        +JournalEntryId Id
        +TransactionReference Reference
        +DateOnly ValueDate
        +DateTimeOffset BookedAt
        +EntryType Type
        +JournalEntryId? Reverses
        +Posting[] Postings
        +Balances() bool
    }
    class Posting {
        +PostingId Id
        +LedgerAccountId Account
        +Money Amount
        +Direction Debit_or_Credit
    }
    class LedgerAccount {
        +LedgerAccountId Id
        +AccountCode Code
        +Currency Currency
        +LedgerAccountType Type
        +NormalBalance Normal
    }
    class Money {
        +long MinorUnits
        +Currency Currency
    }
    JournalEntry "1" *-- "2..*" Posting
    Posting --> LedgerAccount
    Posting --> Money
```

A `JournalEntry` requires at least two postings — a single-sided entry is unrepresentable, not
merely invalid. Making illegal states unconstructible is the pattern to follow throughout the
core contexts.

### Payments — core

**Owns:** payment instructions, their lifecycle, scheme adapters, routing, idempotency records.

**Aggregate:** `Payment`, with an explicit state machine. Payments are long-running and cross
contexts, so the state is the aggregate's most important property.

```mermaid
stateDiagram-v2
    [*] --> Initiated
    Initiated --> Validated: validation passes<br/>(incl. plugin extension point)
    Initiated --> Rejected: validation fails
    Validated --> PendingApproval: workflow required
    PendingApproval --> Authorised: approved
    PendingApproval --> Rejected: declined / expired
    Validated --> Authorised: straight-through
    Authorised --> Executing: submitted to ledger / scheme
    Executing --> Settled: confirmed final
    Executing --> Failed: scheme or ledger rejection
    Settled --> Reversed: compensating entry
    Rejected --> [*]
    Failed --> [*]
    Settled --> [*]
    Reversed --> [*]
```

`Settled` is terminal in the financial sense — it is never edited. `Reversed` is reached by
adding a compensating entry, never by mutating the original. This mirrors the ledger's
append-only rule and is the same principle applied one layer up.

**Scheme adapters are ports.** SEPA, SWIFT, ACH and card network specifics live in
infrastructure adapters behind a `IPaymentSchemeAdapter` port. ISO 20022 message structure never
appears in the domain model. This is what lets a bank add a national scheme as a plugin rather
than a platform change.

### Accounts — core

**Owns:** account lifecycle, product assignment, holds, limits, balance read model.

**Aggregate:** `Account`. Holds are part of the account aggregate, not the ledger, because a hold
is a *reservation of availability*, not a financial event — no money has moved. Only capture
produces a posting. Conflating the two is a common and costly modelling error.

### Customer / Party — supporting

**Owns:** parties (natural and legal persons), KYC status and history, relationships, addresses,
consents.

Deliberately named Party internally, exposed as Customer at the API where that reads better. The
distinction is real: a party exists before it is a customer, and prospects, guarantors and
beneficial owners are parties who may never become customers.

### Cards — supporting

**Owns:** card issuing, lifecycle, authorisation, clearing and settlement matching, disputes.

Cards has the hardest latency requirement in the platform: authorisation decisions answer to a
network timeout in the low hundreds of milliseconds. This shapes its design — local limit and
balance state, decision on cached data, asynchronous reconciliation with Accounts and Ledger. It
is the one context where we accept a read-model dependency inside a synchronous decision path,
and we do so knowingly.

### Lending — supporting

**Owns:** loan origination, schedules, amortisation, disbursement, repayment, delinquency,
provisioning.

### Workflow — supporting

**Owns:** approval processes, maker-checker, four-eyes, task assignment, escalation, SLAs.

A generic engine. It knows nothing about payments or loans; it executes definitions supplied by
configuration or by a bank plugin. Any workflow with a hardcoded reference to a banking concept
is a defect.

### Migration — supporting

**Owns:** legacy adapters, CDC pipelines, dual-write coordination, shadow-mode comparison,
reconciliation and break reporting, cutover state per capability and segment.

The only context permitted to know legacy data structures. It is the anti-corruption layer, and
its existence is what keeps mainframe field names and COBOL copybook semantics out of every
other context. Its lifespan is the lifespan of the migration; it is designed to be deleted.

### Identity & Access, Notification, Audit, Reporting — generic

**Identity & Access:** authentication via Keycloak, RBAC and ABAC policy, token issuance,
delegated access, service identity.

**Notification:** channel-agnostic delivery (email, SMS, push, webhook), templates, preferences,
delivery tracking. Purely event-driven.

**Audit:** immutable, tamper-evident record of every state change and access to sensitive data.
Hash-chained, append-only, retained per regulatory requirement. Consumes events; is never
called synchronously; cannot be written to by any other means.

**Reporting:** read models, regulatory report generation, extracts. Consumes events, owns
denormalised projections, never queries another service's database.

## Ownership and mapping to services

Each context maps to one deployable service with one database schema. This is the default and
the starting point; [ADR-0003](../adr/0003-service-decomposition.md) records when splitting or
merging is justified and why we do not begin with finer granularity.

| Context | Service | Classification | Strangler priority |
| --- | --- | --- | --- |
| Ledger | `ledger-service` | Core | Late — highest risk, migrate last |
| Payments | `payment-service` | Core | Middle — after read paths are proven |
| Accounts | `account-service` | Core | Middle |
| Customer | `customer-service` | Supporting | **Early — usual first capability** |
| Cards | `card-service` | Supporting | Late |
| Lending | `lending-service` | Supporting | Late |
| Workflow | `workflow-service` | Supporting | Early |
| Notification | `notification-service` | Generic | **Earliest — lowest risk** |
| Audit | `audit-service` | Generic | Early |
| Reporting | `reporting-service` | Generic | Early |
| Identity | Keycloak + `identity-service` | Generic | Early |
| Migration | `migration-service` | Supporting | First to arrive, last to leave |

The strangler priority column is a real design output, not documentation decoration. Migration
sequencing runs from low-risk, read-heavy, few-invariant contexts toward the ledger — which
moves last, because it is the one place where being wrong is unrecoverable. Full sequencing is
in [migration strategy](11-migration-strategy.md).
