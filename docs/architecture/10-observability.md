# 10 — Observability

Status: **Accepted** · Decision record: [ADR-0014](../adr/0014-opentelemetry.md)

A distributed, multi-tenant, plugin-extensible banking system cannot be operated by reading logs
on a server. Observability is a design requirement of every service, not something added when
the first incident makes it obvious.

## OpenTelemetry everywhere

One instrumentation API for traces, metrics and logs. Vendor-neutral by deliberate choice —
tenants and the platform operator will not all use the same backend, and over twenty years the
backend will change more than once. Instrumenting to a vendor SDK would make that change a
rewrite.

```mermaid
graph LR
    subgraph SVC["Every service"]
        OTEL[OTel SDK]
    end
    COL[OTel Collector<br/>per cell]
    subgraph BACK["Backends — swappable"]
        PROM[Prometheus]
        TEMPO[Tempo / Jaeger]
        LOKI[Loki / ELK]
    end
    GRAF[Grafana]

    OTEL -->|OTLP| COL
    COL --> PROM
    COL --> TEMPO
    COL --> LOKI
    PROM --> GRAF
    TEMPO --> GRAF
    LOKI --> GRAF
```

The collector runs **per cell**. Telemetry from one tenant never transits another tenant's
infrastructure, and a tenant can have its telemetry exported to its own backend — banks
frequently require this.

## The three mandatory identifiers

Every log line, every metric where cardinality permits, and every span carries:

| Identifier | Purpose |
| --- | --- |
| `tenant.id` | Which bank. Without it, nothing is answerable in a multi-tenant system. |
| `correlation.id` | The business operation, end to end, across every service and async hop. |
| `request.id` | This specific HTTP request. Distinct from correlation — one operation spans many. |

They are propagated automatically through W3C Trace Context and baggage, never passed by hand.
Code that constructs an outbound call without carrying them fails a review, and the shared HTTP
and messaging clients make doing it correctly the default.

`causation.id` joins them on asynchronous paths — the message that caused this one — so an event
can be traced back to the originating request through arbitrary chains of async work.

## Tracing

Every request is traced end to end: gateway, service, database, broker publish, broker consume,
plugin invocation, external scheme call.

**Plugin invocations get their own span**, attributed with plugin id and version. When a bank's
payment latency degrades, the first question is whether it is the platform or the bank's own
plugin, and this makes it answerable in seconds rather than arguments.

Sampling is head-based at a percentage for normal traffic, with **always-sample** for: any error,
any money-moving operation, and anything exceeding a latency threshold. Sampling away a failed
payment to save storage is a false economy — that trace is the one someone will need.

Spans never carry sensitive data. No PAN, no national identifier, no credential, no full request
body. Attributes are identifiers and metadata, and this is verified by test.

## Metrics

**RED for services** — Rate, Errors, Duration on every endpoint and consumer.

**USE for resources** — Utilisation, Saturation, Errors on connection pools, thread pools, queues
and caches.

**Business metrics**, which are the ones that actually detect incidents first:

```
payments_initiated_total{tenant, scheme, currency}
payments_settled_total{tenant, scheme, currency}
payments_failed_total{tenant, scheme, reason}
payment_settlement_duration_seconds{tenant, scheme}
ledger_entries_posted_total{tenant}
ledger_balance_check_failures_total{tenant}
outbox_pending_messages{tenant, service}
outbox_oldest_pending_age_seconds{tenant, service}
plugin_invocation_duration_seconds{tenant, plugin, version, extension_point}
plugin_invocation_failures_total{tenant, plugin, reason}
reconciliation_breaks_total{tenant, capability}
```

`ledger_balance_check_failures_total` should be zero forever. An alert on it firing is a
critical incident, because it means a double-entry invariant did not hold.

`outbox_oldest_pending_age_seconds` is the single best early-warning signal in the platform — if
it is rising, events are not reaching consumers, and every downstream projection is silently
diverging.

**Cardinality is bounded deliberately.** `tenant` is a label; customer id and account id never
are. An unbounded label will take down the metrics backend, and losing observability during an
incident is worse than not having the dimension.

## Logging

Structured, always. Serilog to OTLP. No string interpolation into log messages — a message
template with named properties is queryable, an interpolated string is not.

| Level | Use |
| --- | --- |
| `Error` | Something failed that requires attention. Actionable. |
| `Warning` | Degraded, handled — a retry, a circuit opening, a fallback taken. |
| `Information` | Business-significant events: payment initiated, entry posted, cutover changed. |
| `Debug` | Diagnostic detail. Off in production, switchable per tenant at runtime. |

**Never logged:** credentials, tokens, PAN, CVV, national identifiers, full request bodies of
sensitive endpoints. Enforced with a Serilog destructuring policy that redacts by type rather
than relying on each call site to remember.

An `Error` that fires routinely and that nobody acts on trains people to ignore errors. Either
it is actionable, or it is a `Warning`, or it is removed.

## Health

| Endpoint | Semantics |
| --- | --- |
| `/health/live` | Process is functioning. **Checks no dependencies.** |
| `/health/ready` | Can serve traffic. Checks dependencies it cannot work without. |
| `/health/startup` | Initialisation complete. |

The distinction between live and ready is not pedantry. A liveness probe that checks the database
will, during a brief database blip, restart every pod simultaneously — turning a recoverable
degradation into a full outage. Liveness answers "is this process wedged"; readiness answers
"should traffic come here".

## SLOs and alerting

Alerts fire on **symptoms users experience**, not on causes. High CPU is not an alert; payment
success rate falling below its objective is.

Indicative objectives, agreed per tenant contractually:

| Service level indicator | Objective |
| --- | --- |
| Payment API availability | 99.95% |
| Payment initiation latency (p99) | < 500 ms |
| Card authorisation latency (p99) | < 300 ms |
| Ledger posting latency (p99) | < 100 ms |
| Event delivery lag (p99) | < 5 s |

Every alert links to a runbook. An alert without a runbook wakes someone up to improvise, which
is how a small incident becomes a large one. See the
[runbook template](../operations/runbook-template.md).

## Per-tenant visibility

Each bank sees its own telemetry and only its own: dashboards for its transaction volumes,
latencies and error rates, and specifically for **its own plugins' performance**. Making a
bank's plugin latency visible to that bank is the most effective mechanism available for keeping
plugins fast — far more effective than a policy document.

The platform operator sees across tenants for capacity and fleet health, and that view is
governed by the same access controls and audited like any other access to tenant data.
