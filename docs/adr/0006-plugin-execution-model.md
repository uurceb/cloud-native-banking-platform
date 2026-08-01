# ADR-0006 — Tiered plugin execution model

- **Status:** Accepted
- **Date:** 2026-08-01
- **Deciders:** Chief Software Architect, Security
- **Related:** [plugin architecture](../architecture/05-plugin-architecture.md)

## Context

Banks must be able to inject their own behaviour — fraud rules, transfer validation, AML
screening, notification channels — without modifying platform code. That capability is what
makes the platform-first rule sustainable; without it, banks will demand forks and the platform
will fragment.

But a plugin is code the platform team did not write, cannot fully review, and cannot trust to
be fast, correct, or well-intentioned. The plugin runs inside a system that moves money.

The .NET runtime constrains the options. `AssemblyLoadContext` provides assembly isolation and
unloading, but it is **not a security boundary**: loaded code can call `Environment.Exit`,
allocate without bound, spawn threads, and reflect into the host. .NET has no supported in-process
sandbox — Code Access Security was removed for exactly the reason that it did not work.

## Decision

A three-tier model, selected per extension point and per trust level:

**Tier 3 — declarative policy (OPA/Rego).** No arbitrary code. Preferred wherever the requirement
is a decision over supplied data. Inspectable, testable, auditable, and it cannot hang.

**Tier 2 — out-of-process, gRPC to a plugin host pod. The default for bank-authored code.**
OS-level CPU and memory limits, independent crash and restart, no shared heap, default-deny
network egress.

**Tier 1 — in-process, collectible `AssemblyLoadContext`.** Reserved for first-party plugins and
reviewed third-party plugins where latency genuinely prohibits a network hop — card
authorisation being the real case. **This is a trust decision, not a technical safeguard**, and
is recorded as such.

Every tier is wrapped in the same guardrails: timeout, circuit breaker, concurrency limit,
declared failure policy, full telemetry attributed to plugin id and version.

## Alternatives considered

**In-process only, via `AssemblyLoadContext`.** Lowest latency, simplest deployment. Rejected as
a default because a plugin that hangs or leaks takes a banking service with it. `ALC` isolates
assemblies, not resources — a common and dangerous misreading of what it provides.

**Out-of-process only.** Uniform, strongest isolation, simplest to reason about. Rejected as
*sole* mechanism because card authorisation operates against a network timeout in the low
hundreds of milliseconds, and an unconditional gRPC hop on that path is not affordable. Tier 1
exists specifically for that case.

**WebAssembly (Wasmtime / Extism).** Genuinely strong in-process sandboxing with real resource
limits, and it would allow plugins in several languages. Seriously considered and not chosen
*yet*: the .NET-to-WASM host story is still maturing, the developer experience for a bank's .NET
team is markedly worse than writing a plain class library, and debugging is harder. This is the
most likely future replacement for Tier 2 and the revisit condition is stated below.

**Scripting (C# scripting, Lua).** Rejected — same isolation problem as in-process assemblies,
plus worse tooling, worse performance and no type safety against the SDK contract.

**Webhooks to bank-hosted endpoints.** Perfect isolation; the code runs on the bank's own
infrastructure. Rejected as the primary model because latency and availability then depend on
the bank's hosting, which is unacceptable inside a payment authorisation path. Retained as an
option for non-latency-critical integration extension points.

## Consequences

**Easier:** a hostile or defective plugin cannot take down a banking service; resource limits are
enforced by the operating system rather than hoped for; plugin behaviour is fully observable and
attributable; banks can deploy plugins on their own cadence.

**Harder:** three execution models to build, document and support. Tier 2 adds gRPC latency and
serialisation cost to every invocation. Data crossing the process boundary must be explicitly
modelled — which is a benefit for coupling and a cost in effort. Tier 1 carries residual risk
that is accepted, documented, and gated by review rather than eliminated.

**Now required:** every extension point declares its tier and its failure policy — there is no
default, because failing open is right for notifications and wrong for fraud screening. Plugin
artefacts are signed, digest-pinned, scanned and accompanied by an SBOM. Contract tests ship in
the SDK so incompatibility fails in the bank's own CI. Plugin latency is on the bank's own
dashboard, because visibility to the author is the most effective performance control available.

## Revisit if

The .NET WebAssembly hosting story matures to the point where Wasmtime or Extism gives Tier 2's
isolation at Tier 1's latency with an acceptable developer experience. That would collapse three
tiers into two and remove the residual Tier 1 risk — a clear improvement, worth revisiting
deliberately rather than waiting to stumble into.
