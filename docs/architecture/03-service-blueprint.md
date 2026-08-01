# 03 — Service Blueprint

Status: **Accepted**

Every service in this platform has the same internal shape. Uniformity is the point: an engineer
who can navigate one service can navigate all of them, and that property has to survive two
decades of staff turnover.

## Layering

```mermaid
graph TB
    subgraph HOST["Host — ASP.NET Core"]
        EP[Endpoints]
        COMP[Composition Root]
    end
    subgraph INFRA["Infrastructure — adapters"]
        EFC[EF Core<br/>write model]
        DAP[Dapper<br/>read model]
        MSG[Messaging]
        EXT[External clients]
        SEC[Vault, cache]
    end
    subgraph APP["Application — use cases"]
        CMD[Commands & Handlers]
        QRY[Queries & Handlers]
        PORT[Ports — interfaces]
    end
    subgraph DOM["Domain — the model"]
        AGG[Aggregates & Entities]
        VO[Value Objects]
        DE[Domain Events]
        DS[Domain Services]
    end

    HOST --> APP
    HOST -.->|wires only| INFRA
    INFRA -->|implements| PORT
    APP --> DOM
    INFRA --> DOM
```

**The dependency rule: dependencies point inward, always.** Domain depends on nothing.
Application depends only on Domain. Infrastructure implements ports declared in Application.
The Host wires everything together and is the only place that knows about all layers.

This is enforced by architecture tests that fail the build, not by review discipline. Review
discipline degrades; a failing build does not. See
[testing strategy](13-testing-strategy.md).

### What lives where

**Domain** — aggregates, entities, value objects, domain events, domain services,
specifications, and the exceptions that express broken invariants.

No EF Core attributes. No `System.Text.Json` attributes. No `DateTime.UtcNow` — time is injected
as `TimeProvider`, because a domain that reads the system clock cannot be tested and cannot be
replayed. No `IConfiguration`, no logging, no HTTP.

The test for whether something belongs in Domain: could it be true of this bank's business if
the system were run on paper? If yes, it is domain. If it is about databases, wire formats or
transport, it is not.

**Application** — one class per use case. Commands mutate, queries read, and they do not share
a model. Transaction boundaries are set here, not in Domain and not in Infrastructure. Ports are
declared here as interfaces, expressed in the language of the application's needs
(`IAccountRepository`, `IPaymentSchemeGateway`) rather than of the technology
(`IPostgresClient`).

Orchestration lives here; business rules do not. A handler that contains an `if` about money is
usually a missing domain method.

**Infrastructure** — everything that touches the outside world. EF Core mappings and
repositories, Dapper read queries, RabbitMQ publishers and consumers, HTTP clients for schemes
and bureaux, Vault, Redis, blob storage, the outbox processor.

Adapters are replaceable by definition. If replacing PostgreSQL with something else would
require touching Application or Domain, the port was wrong.

**Host** — ASP.NET Core. Minimal API endpoints, request and response DTOs, mapping to and from
application commands, authentication and authorisation attributes, health endpoints, OpenAPI,
and the composition root.

Endpoints are thin to the point of being boring: bind, map, dispatch, translate the result to a
status code. An endpoint containing business logic is a defect.

**Contracts** — a separate, independently versioned assembly holding public DTOs and integration
events. This is what other contexts and bank SDKs depend on. It changes under semantic
versioning rules and never depends on Domain — coupling the published contract to the internal
model would make every internal refactor a breaking external change. See
[API design](08-api-design.md).

## Project layout

```
src/Payments/
├── Platform.Payments.Domain/
│   ├── Payments/                  Payment aggregate, state machine, events
│   ├── Schemes/                   Scheme-agnostic routing concepts
│   ├── ValueObjects/              Money, Iban, PaymentReference
│   └── Abstractions/              Domain service interfaces
├── Platform.Payments.Application/
│   ├── Commands/                  InitiatePayment, AuthorisePayment, …
│   ├── Queries/                   GetPayment, ListPayments, …
│   ├── Ports/                     ILedgerGateway, IPaymentRepository, …
│   └── Behaviours/                Validation, transaction, idempotency, logging
├── Platform.Payments.Infrastructure/
│   ├── Persistence/               DbContext, configurations, migrations, repositories
│   ├── ReadModel/                 Dapper queries
│   ├── Messaging/                 Publishers, consumers, outbox processor
│   ├── Schemes/                   SEPA, SWIFT, ACH adapters
│   └── Plugins/                   Extension point invocation
├── Platform.Payments.Contracts/   Public DTOs and integration events — versioned
├── Platform.Payments.Api/         Host, endpoints, composition root
└── tests/
    ├── …Domain.UnitTests/
    ├── …Application.UnitTests/
    ├── …IntegrationTests/         Testcontainers: real Postgres, real RabbitMQ
    ├── …ContractTests/
    └── …ArchitectureTests/
```

Folders inside Domain and Application are named after **domain concepts**, not technical roles.
`Payments/`, `Schemes/` — not `Entities/`, `Interfaces/`, `Helpers/`. Technical-role folders
scatter one concept across four directories and make the model harder to see.

## Cross-cutting concerns

Handled as a pipeline in Application rather than scattered through handlers. Order matters:

```mermaid
graph LR
    R[Request] --> L[Logging &<br/>correlation]
    L --> A[AuthZ<br/>policy]
    A --> V[Validation]
    V --> I[Idempotency]
    I --> T[Transaction]
    T --> H[Handler]
    H --> O[Outbox<br/>flush]
    O --> Resp[Response]
```

Idempotency sits *outside* the transaction so a replayed request short-circuits without opening
one. The outbox flush sits *inside* it, because atomicity between state change and event
publication is the entire point of the pattern. Reversing either of these breaks a guarantee
that the rest of the architecture depends on.

## Every service exposes the same operational surface

Non-negotiable, because the deployment and observability tooling assumes it:

| Endpoint | Purpose |
| --- | --- |
| `GET /health/live` | Process is alive. Never checks dependencies — a liveness probe that fails on a slow database causes cascading restarts. |
| `GET /health/ready` | Ready for traffic. Checks dependencies it genuinely cannot serve without. |
| `GET /health/startup` | Startup completion, for slow-initialising services. |
| `GET /metrics` | Prometheus exposition. |
| `GET /openapi/v1.json` | OpenAPI document. |

Every log line, metric and span carries `TenantId`, `CorrelationId` and `RequestId`. See
[observability](10-observability.md).

## Service template

New services are generated from a template so this structure is the default rather than an act
of discipline. The template ships with the layer projects, the architecture tests, the health
endpoints, the OpenTelemetry wiring, the outbox, a Helm chart and a CI workflow already in
place.

The intent is that the cheapest way to build a service is the correct way. Where the
architecture depends on people remembering something, it will eventually not happen.
