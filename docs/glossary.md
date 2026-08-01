# Glossary — Ubiquitous Language

Status: **Accepted**

Banking vocabulary is precise, and the same English word means different things in different
contexts. This glossary is the contract: these terms mean exactly this, in code, in documents,
in APIs and in conversation. Where a term means something different inside a particular bounded
context, that is stated explicitly rather than papered over.

## Platform terms

**Tenant** — one bank, running in its own isolated cell. The unit of isolation, licensing,
configuration and deployment. Never a customer of a bank.

**Cell** — the complete isolated runtime for one tenant: cluster, database, cache, broker,
secrets and storage. See [multi-tenancy](architecture/04-multi-tenancy.md).

**Control plane** — the platform operator's services: tenant provisioning, feature and licence
management, plugin registry. Holds no customer data and is never in a transaction path.

**Data plane** — the banking services running inside a tenant cell. This is where money moves.

**Extension point** — a published, versioned interface at which a bank may inject behaviour.
Owned by the platform, generic across banks.

**Plugin** — a bank-authored unit of behaviour bound to one or more extension points. Deployed
independently of the platform, never compiled into it.

**Feature flag** — runtime switch for platform behaviour, evaluated per tenant, per role, per
user or per request.

**Licensed feature** — a capability a tenant is contractually entitled to. Enforced by the
platform, not by the bank's configuration.

## Party and identity

**Party** — any legal entity known to the bank: a natural person or an organisation. The
neutral term used when the relationship is not yet specified.

**Customer** — a party with a banking relationship. A party becomes a customer through
onboarding; a customer never stops being a party.

**KYC** — Know Your Customer. The regulatory identification and verification process a party
completes before, and periodically after, becoming a customer.

**Beneficial owner** — the natural person who ultimately owns or controls an organisation
party. Required for corporate onboarding.

**User** — an authenticated principal in the identity system. A user may act on behalf of a
customer, but user and customer are distinct concepts and are never conflated.

## Accounts and ledger

**Account** — a banking product instance held by a customer: current, savings, loan, card,
nostro, suspense. Has a lifecycle, a currency and an owner.

**Ledger account** — an entry in the double-entry ledger. Related to but *not* the same as an
account: one banking account maps to one or more ledger accounts, and the ledger also contains
internal accounts with no customer.

**Posting** — a single debit or credit against a ledger account. Immutable once written.

**Journal entry** — a balanced set of postings representing one financial event. Debits equal
credits, always, with no exception and no configuration to disable it.

**Balance** — derived from postings. Distinguish carefully:
- *Booked balance* — sum of settled postings.
- *Available balance* — booked balance minus holds, plus any overdraft limit.
- *Pending* — authorised but not yet settled amounts.

Quoting "the balance" without qualification is a defect in a specification.

**Hold / authorisation** — a reservation against available balance that has not yet produced a
settled posting. Expires if not captured.

**Value date** — the date on which a transaction affects interest calculation. Distinct from
booking date, which is when it was recorded.

## Payments

**Payment** — an instruction to move money, potentially crossing bank boundaries. Has a
lifecycle spanning initiation, validation, authorisation, execution and settlement.

**Transfer** — movement of money between accounts within the same bank. Settles on the internal
ledger without a scheme.

**Scheme** — an external payment rail: SEPA, SWIFT, ACH, Faster Payments, card networks.
Accessed only through an adapter; scheme detail never leaks into the domain.

**Settlement** — the point at which the movement of funds becomes final and irrevocable.

**Reversal** — a compensating journal entry that undoes the financial effect of an earlier one.
The ledger is append-only, so nothing is ever deleted or edited to achieve this.

**Idempotency key** — a client-supplied identifier that guarantees a mutating request executes
at most once, however many times it is delivered. Mandatory on every money-moving API.

## Migration

**Strangler fig** — the pattern by which the platform incrementally takes over capabilities
from a legacy core until the legacy system can be decommissioned.

**Anti-corruption layer (ACL)** — the translation boundary that keeps legacy data models and
vocabulary out of the platform's domain model.

**CDC** — Change Data Capture. Streaming changes out of the legacy database to build read
models on the platform without modifying the legacy application.

**Shadow mode** — running a capability on the platform in parallel with legacy, comparing
results, with the platform's output discarded. Proves correctness under real traffic at zero
customer risk.

**Dual write** — writing to both legacy and platform on the same operation during transition.
Requires an explicit authoritative side and a reconciliation process.

**Reconciliation** — systematic comparison of platform and legacy state, producing a break
report. A first-class component during migration, not a script.

**Cutover** — the point at which the platform becomes authoritative for a capability. Always
per capability and per segment, never for the whole bank at once. Always reversible.

## Architecture

**Bounded context** — a boundary within which a model and its language are internally
consistent. Owns its data. Communicates with other contexts only through published contracts.

**Aggregate** — a consistency boundary within a context. Loaded and saved as a unit; invariants
hold at its edge.

**Domain event** — something that happened, in the past tense, inside a context.

**Integration event** — a versioned, published fact emitted for other contexts to consume.
Distinct from a domain event: internal events are free to change, published ones are a contract.

**Outbox** — the table that makes a database write and an event publication atomic. See
[ADR-0007](adr/0007-transactional-outbox.md).

**Saga** — a long-running process coordinating steps across contexts, with a compensating action
for each step. Used because distributed transactions are not available.
