# /platform — Platform Kernel

Cross-cutting capability that every service depends on, and the control plane that operates the
fleet. This is the part of the codebase that makes the services in [`/src`](../src/) into a
platform rather than a set of applications.

```
/platform
├── Kernel/            Shared kernel: Money, Currency, identifiers, TenantContext, Result
├── Tenancy/           Tenant resolution, context propagation, per-tenant configuration
├── Features/          Feature flags, licence entitlement evaluation
├── PluginHost/        Isolated plugin execution — the three tiers
├── Messaging/         Outbox, publisher, consumer, idempotent delivery
├── Observability/     OpenTelemetry wiring, correlation, redaction policies
├── Security/          AuthN/AuthZ primitives, Vault integration, field encryption
├── Gateway/           YARP edge gateway, including strangler routing
└── ControlPlane/      Tenant engine, licence engine, plugin registry
```

## The shared kernel is deliberately small

`Kernel` holds only what genuinely belongs to every context: `Money` and `Currency`
([ADR-0009](../docs/adr/0009-money-representation.md)), strongly-typed identifiers,
`TenantContext`, and a small set of result and error types.

The temptation with a shared kernel is to grow it, because putting something there is easier than
deciding which context owns it. That temptation is the mechanism by which bounded contexts stop
being bounded — every addition couples every service to every other service's release cycle.

The test for admission: is this a concept that is *identical* in every context, with no context
holding a more authoritative version? `Money` passes. `Customer` does not, and never will.

## Control plane boundaries

Two rules, both load-bearing:

**The control plane holds no customer data.** Tenant metadata, licences, plugin versions and
configuration only. See [multi-tenancy](../docs/architecture/04-multi-tenancy.md).

**The control plane is never in a request path.** If it is entirely down, every tenant cell keeps
processing payments. Entitlements resolve from a local cache. Any design that puts a synchronous
control plane call into a banking transaction is rejected on that basis alone.

## Status

Empty. See [CONTRIBUTING.md](../CONTRIBUTING.md).
