# ADR-0013 — YARP as edge gateway and strangler control point

- **Status:** Accepted
- **Date:** 2026-08-01
- **Deciders:** Chief Software Architect
- **Related:** [ADR-0010](0010-strangler-fig-migration.md), [system context](../architecture/01-system-context.md)

## Context

Every request into a tenant cell needs authentication, rate limiting, tenant resolution, routing
and observability applied consistently. Implementing these per service guarantees inconsistency.

More importantly, the strangler fig migration ([ADR-0010](0010-strangler-fig-migration.md))
requires a **control point** that can route a request to either the platform or the legacy core,
decided per capability and per customer segment, changed without redeployment, and reverted in
seconds.

That requirement is not something a generic gateway satisfies out of the box: the routing
decision depends on the customer's segment, which requires evaluating a rule against the
authenticated principal and the requested capability. It is the gateway's most important job in
this platform.

## Decision

**YARP** (Yet Another Reverse Proxy) as the edge gateway inside each tenant cell.

Responsibilities:

- Authentication — token validation against the tenant's Keycloak realm, with caching so
  Keycloak is not a per-request dependency.
- Tenant resolution and context propagation.
- Rate limiting, per client and per tenant.
- Request correlation — issue or propagate `correlation.id` and `request.id`.
- Routing to services.
- **Strangler routing** — per capability, per segment, to platform or legacy.

Strangler routing rules are configuration, changeable at runtime without deployment. Reverting a
cutover is a rule change, and it takes effect immediately.

## Alternatives considered

**Kong, Envoy, NGINX, or a cloud-managed gateway.** Mature, feature-rich, well understood. The
generic capabilities — auth, rate limiting, routing — are all present and in some cases better.
Rejected because the strangler routing logic is custom and domain-aware: it must resolve a
customer's migration segment, evaluate the capability's cutover state, and apply the bank's
routing rules. In these gateways that means a Lua script, a WASM filter, or an external
authorisation service — all of which put our most critical migration logic in a constrained
extension mechanism in a language and toolchain separate from the rest of the platform.

**API gateway as a managed cloud service.** Rejected additionally because it varies by cloud
provider, and the platform must deploy to whichever cloud a tenant's residency requirements
dictate.

**Service mesh ingress only** (Istio, Linkerd). Excellent for service-to-service mTLS and
observability, and we may use a mesh for exactly that. Rejected as the edge gateway for the same
reason: the strangler routing logic does not belong in mesh configuration.

**No gateway; each service handles its own concerns.** Rejected — guarantees inconsistency in
authentication and rate limiting, and provides no place at all for strangler routing.

**YARP — chosen.** It is a .NET library, not a product, which is the decisive property: routing
rules are ordinary C#, tested with the same tooling as everything else, sharing the platform's
domain types for capability and segment. The strangler control point is first-class code rather
than a script in a sidecar.

## Consequences

**Easier:** strangler routing is written, tested and reviewed like any other platform code, in
the same language and with access to the same domain concepts; cross-cutting concerns are applied
in exactly one place; the gateway is deployable to any cloud; correlation identifiers are issued
at a single entry point.

**Harder:** we own and operate a gateway rather than consuming a product, so the generic
capabilities that Kong or Envoy ship — advanced rate limiting algorithms, a plugin ecosystem, a
management UI — are ours to build if we need them. The gateway is on the critical path for every
request, so it must be highly available and its performance is everyone's performance. It is also
a natural place for scope creep: business logic will be proposed for it repeatedly and must be
refused.

**Now required:** the gateway deploys blue/green, because a routing misconfiguration is
immediately customer-visible and instant reversal matters more than resource efficiency (see
[deployment architecture](../architecture/12-deployment-architecture.md)). Strangler routing
rules are versioned, audited, and changing one is an audited privileged operation. Token
validation results are cached. The gateway carries no business logic beyond routing, auth and
rate limiting — enforced in review.

## Revisit if

Generic gateway needs grow to where maintaining our own becomes a distraction. The likely
resolution is a hybrid — a standard gateway for generic concerns, with strangler routing behind
it as a dedicated platform service — rather than moving routing logic into a foreign extension
mechanism.
