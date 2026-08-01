# 06 — Event-Driven Architecture

Status: **Accepted** · Decision record: [ADR-0007](../adr/0007-transactional-outbox.md)

## Where events are used, and where they are not

Events decouple **bounded contexts**. Inside a context, a direct method call is simpler,
synchronous, transactional and easier to debug — using events there buys nothing and costs
clarity.

| Situation | Mechanism |
| --- | --- |
| Within an aggregate | Direct call |
| Between aggregates, same context | Domain event, handled in-process |
| Between contexts, caller needs an answer now | Synchronous call through a published contract — used sparingly |
| Between contexts, caller does not need an answer | **Integration event** |
| Notifying downstream consumers of a fact | **Integration event** |
| Coordinating a multi-step process across contexts | **Saga** |

A synchronous cross-context call couples availability: if Payments cannot function when
Reporting is down, we have built a distributed monolith with worse failure characteristics than
an actual monolith. Every synchronous cross-context dependency is justified explicitly in the
relevant design or it does not merge.

## Domain events versus integration events

Conflating these is the most common and most damaging mistake in event-driven systems.

**Domain events** are internal. They express something that happened in the model, they use the
context's own vocabulary, and they are free to change with any refactor. They never leave the
service.

**Integration events** are published facts and therefore a **public contract**, with the same
stability obligations as an HTTP API. They live in the `Contracts` assembly, they are versioned,
and changing one breaks consumers.

The translation is explicit — a domain event is mapped to an integration event, never
serialised and published directly:

```mermaid
graph LR
    A[Aggregate] -->|raises| DE[Domain Event<br/>internal, unstable]
    DE --> H[Handler]
    H -->|maps to| IE[Integration Event<br/>public, versioned]
    IE --> OB[(Outbox)]
    OB --> B[[Broker]]
    B --> C[Other contexts]
```

Publishing a domain event directly welds the internal model to every consumer, and the first
internal rename becomes a breaking change for the whole platform. The mapping step is a small,
permanent cost that buys the freedom to refactor.

### Event design rules

- **Past tense, always.** `PaymentSettled`, not `SettlePayment`. An event is a fact that has
  already happened; a command is a request that may be refused.
- **Carry the identifier and the facts that will not change.** Not the whole aggregate — that
  couples consumers to your model and goes stale in flight.
- **Immutable.** An event is history; history is not edited.
- **Self-describing envelope:** event id, type, version, occurred-at, tenant id, correlation id,
  causation id.

```json
{
  "eventId": "018f4c1e-...",
  "eventType": "payments.payment.settled",
  "eventVersion": 1,
  "occurredAt": "2026-08-01T09:14:22.481Z",
  "tenantId": "bank-a",
  "correlationId": "018f4c1d-...",
  "causationId": "018f4c1c-...",
  "payload": {
    "paymentId": "...",
    "amount": { "minorUnits": 125000, "currency": "EUR" },
    "settledAt": "2026-08-01T09:14:22.400Z"
  }
}
```

`causationId` is what makes a distributed system debuggable — it identifies the message that
caused this one, so any event can be traced back to the originating request through arbitrary
chains of asynchronous work.

## The transactional outbox

The problem: a service must change state *and* publish an event, atomically. A database
transaction and a broker publish are two separate systems, so a crash between them either loses
the event or publishes one for a change that rolled back. In a banking ledger, both outcomes are
unacceptable.

The solution: write the event to an outbox table **inside the same database transaction** as the
state change. A separate processor publishes from the outbox and marks rows dispatched.

```mermaid
sequenceDiagram
    participant H as Handler
    participant DB as PostgreSQL
    participant P as Outbox Processor
    participant B as Broker

    rect rgb(240,248,255)
    Note over H,DB: single transaction
    H->>DB: persist aggregate change
    H->>DB: insert outbox row
    H->>DB: COMMIT
    end

    P->>DB: poll unsent (FOR UPDATE SKIP LOCKED)
    P->>B: publish
    B-->>P: ack
    P->>DB: mark dispatched
```

This gives **at-least-once** delivery, not exactly-once. Exactly-once delivery does not exist in
a distributed system; exactly-once *effect* does, and it is achieved by making consumers
idempotent. Every consumer deduplicates on `eventId`. This is mandatory, verified by integration
tests that deliver every event twice, and non-negotiable — a consumer that is not idempotent is
a latent financial defect.

`FOR UPDATE SKIP LOCKED` lets multiple processor instances work the outbox concurrently without
contention or double-publishing.

## Ordering

Global ordering is not provided and should not be assumed. Ordering is guaranteed **per
partition key**, which is the aggregate id. All events for one payment arrive in order; events
for different payments have no ordering relationship.

Consumers must tolerate out-of-order arrival across aggregates. Where a consumer genuinely needs
ordering it does not have, the fix is a version number on the event and a check on the consumer
side, not an attempt to impose global ordering on the broker.

## Sagas

Distributed transactions are not available — see [ADR-0003](../adr/0003-service-decomposition.md).
Multi-context processes are coordinated by sagas with explicit compensation for each step.

```mermaid
sequenceDiagram
    participant S as Payment Saga
    participant A as Accounts
    participant L as Ledger
    participant X as Scheme Adapter

    S->>A: reserve funds (hold)
    A-->>S: held
    S->>L: post debit
    L-->>S: posted
    S->>X: submit to scheme
    X-->>S: rejected

    Note over S: compensate, in reverse order
    S->>L: post reversing entry
    S->>A: release hold
    S->>S: mark payment Failed
```

We use **orchestrated** sagas — a coordinator that owns the process state — rather than
choreographed ones for anything involving money. Choreography spreads process knowledge across
services so that no single place can answer "why is this payment stuck", which is the first
question asked in every payment incident. Orchestration keeps that answer in one queryable
place. Choreography is acceptable for simple downstream fan-out such as notifications.

Compensation is not rollback. The debit *happened*, and it stays in the ledger forever; a
reversing entry is added alongside it. The audit trail shows both, which is exactly what a
regulator expects to see.

## Broker choice

**RabbitMQ is the default.** Sufficient throughput for banking transaction volumes, mature
operationally, straightforward per-tenant deployment, good routing semantics, dead-letter
handling that works.

**Kafka is optional, per tenant.** Justified by genuine need: very high throughput, long
retention with replay, or event-sourced projections rebuilt from history. It is not the default
because it is significantly heavier to operate correctly — per tenant, and there are many
tenants.

Both sit behind a messaging port. A service publishes to an abstraction; the broker is an
infrastructure adapter. A tenant on Kafka and a tenant on RabbitMQ run identical service code.

## Failure handling

```mermaid
graph LR
    M[Message] --> C{Consume}
    C -->|success| D[Done]
    C -->|transient| R[Retry with<br/>exponential backoff]
    R --> C
    C -->|exhausted| DLQ[(Dead Letter Queue)]
    C -->|poison| DLQ
    DLQ --> OPS[Alert + runbook:<br/>inspect, fix, replay]
```

A dead-letter queue with no alert and no runbook is a silent data-loss mechanism. Every DLQ in
this platform has both — the alert is part of the definition of done for a consumer, and the
runbook states how to inspect, correct and replay. See the
[runbook template](../operations/runbook-template.md).
