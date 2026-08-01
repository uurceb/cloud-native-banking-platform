# ADR-0014 — OpenTelemetry for all telemetry

- **Status:** Accepted
- **Date:** 2026-08-01
- **Deciders:** Chief Software Architect, Operations
- **Related:** [observability](../architecture/10-observability.md)

## Context

A request in this platform crosses the gateway, several services, a database, a message broker,
asynchronous consumers, plugin invocations and external scheme calls — inside a tenant cell,
across many tenant cells. Diagnosing a problem without distributed tracing is not feasible.

Two constraints shape the choice of instrumentation:

**The backend will change.** Over twenty years, more than once. Prometheus, Grafana, Tempo and
Loki are current choices, not permanent ones.

**Tenants have their own requirements.** Banks frequently require telemetry exported to their own
observability platform, and those platforms differ per bank.

Instrumenting against a specific vendor's SDK would make both of these a re-instrumentation of
every service.

## Decision

**OpenTelemetry for traces, metrics and logs**, in every service, with no exceptions.

Telemetry is exported via OTLP to an **OpenTelemetry Collector running per tenant cell**, which
routes to backends. Default backends are Prometheus, Tempo and Loki, surfaced through Grafana;
a tenant may have telemetry additionally or alternatively exported to its own platform by
changing collector configuration — no application change.

Every log line, span, and metric where cardinality permits carries `tenant.id`,
`correlation.id` and `request.id`, propagated automatically via W3C Trace Context and baggage.

Serilog remains the logging API in .NET, configured to emit through OTLP — a familiar developer
experience over a vendor-neutral transport.

## Alternatives considered

**Vendor SDK directly** (Datadog, New Relic, Application Insights). Better out-of-the-box
experience, richer auto-instrumentation, less configuration. Rejected: it welds every service to
one vendor, makes per-tenant backend choice impossible, and makes changing vendor a project
touching every service. For a platform with this lifespan and this tenant model, that coupling
is disqualifying.

**Prometheus + Jaeger client libraries directly.** Open source, no vendor lock-in, mature.
Rejected because it is three separate instrumentation APIs with three propagation mechanisms and
no shared context between traces, metrics and logs. OpenTelemetry exists precisely because that
combination was unsatisfactory in practice.

**Logs only, no tracing.** Cheapest. Rejected outright — logs cannot reconstruct a request path
across asynchronous hops, and asynchronous hops are where this platform's hard problems live.

**OpenTelemetry — chosen.** Vendor-neutral, a CNCF standard with broad industry commitment,
unified across all three signals, with a collector that decouples the application entirely from
backend choice.

## Consequences

**Easier:** backends are swappable without touching application code; per-tenant telemetry export
is a collector configuration change; one instrumentation API for all three signals with shared
context; traces, metrics and logs correlate through the same identifiers; auto-instrumentation
covers ASP.NET Core, HttpClient, EF Core and RabbitMQ without manual work.

**Harder:** the collector is additional infrastructure to operate, per cell. OpenTelemetry's .NET
logging story has matured more recently than traces and metrics and needs care. Auto-instrumented
spans require configuration to avoid excessive volume. Sampling is now our decision to make and
get right rather than a vendor default.

**Now required:** OTel wiring is in the service template, so it is present by default rather than
remembered. Metric cardinality is bounded deliberately — `tenant` is a label, customer and account
identifiers never are, because an unbounded label takes down the metrics backend precisely when
it is most needed. Sampling always retains errors, money-moving operations, and anything above a
latency threshold. Spans never carry sensitive data, verified by test. Plugin invocations get
their own attributed spans, so bank-plugin latency is distinguishable from platform latency in
seconds rather than in argument.

## Revisit if

Nothing foreseeable. The point of this decision is that backend changes do not require revisiting
it — that is what it buys.
