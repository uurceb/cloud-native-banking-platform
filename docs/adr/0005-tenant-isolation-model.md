# ADR-0005 — Cell-per-tenant isolation

- **Status:** Accepted
- **Date:** 2026-08-01
- **Deciders:** Chief Software Architect, Security, Operations
- **Related:** [multi-tenancy](../architecture/04-multi-tenancy.md)

## Context

The platform serves multiple banks from one codebase. Each bank's data is subject to banking
secrecy law, data protection regulation, and supervisory expectations about infrastructure
segregation. Several jurisdictions impose data residency requirements. Banks routinely require
contractual assurance that their data is not co-resident with a competitor's.

Beyond regulation there is commercial reality: a single cross-tenant data leak would end the
platform's viability. No amount of subsequent engineering recovers from one bank's customer data
appearing in another bank's system.

## Decision

**One cell per tenant.** Each bank gets its own Kubernetes cluster (or hard-isolated namespace
with dedicated nodes), PostgreSQL instance, Redis, RabbitMQ, Vault namespace, object storage,
Keycloak realm and encryption keys.

Shared: source code, container images, Helm charts, the control plane. Nothing that holds or
touches customer data.

There is no shared customer database and no tenant discriminator column on customer data.

## Alternatives considered

**Shared database, tenant discriminator column.** Cheapest by a wide margin, and the standard
SaaS approach. Rejected because a single missing `WHERE TenantId = @t` produces a cross-tenant
data leak, and every mitigation — row-level security, global query filters, review discipline —
is a defence against a bug class that can instead be made *structurally impossible*. In banking
the consequence of that bug is regulatory action and commercial death. The cost saving is not
worth a residual probability.

**Shared cluster, database per tenant.** Removes the leak class and keeps infrastructure costs
moderate. Genuinely the strongest alternative. Rejected on three grounds: supervisory
expectations frequently extend to compute and network segregation, not just data; a noisy or
compromised tenant workload still shares a control plane and node pool; and per-tenant upgrade
cadence — which banks insist on — is awkward when the cluster is shared.

**Cell per tenant — chosen.** Isolation is a property of the deployment topology rather than of
application correctness. Compromising one tenant requires a Kubernetes-level or cloud-account
-level failure, not a forgotten predicate.

## Consequences

**Easier:** cross-tenant leakage requires infrastructure-level failure rather than an
application bug; blast radius of any incident is one bank; data residency is satisfied by cell
placement; per-tenant version pinning and upgrade windows become natural; per-tenant cost is
directly measurable.

**Harder — and this is the significant cost:**

*Infrastructure cost is far higher.* N clusters, N database instances, N brokers. There is no
economy of scale in the data plane.

*Operational load multiplies.* N upgrade paths, N monitoring targets, N backup regimes, N
restore drills.

*A fleet-wide problem must be fixed N times*, or at least rolled out N times.

*Small tenants are uneconomic* at the low end, which constrains commercial targeting.

**Now required:** complete provisioning automation — a cell must be creatable and destroyable
with no manual steps, because manual steps do not scale to N and are where mistakes happen.
GitOps for all cell state ([ADR-0015](0015-gitops-with-argocd.md)). Fleet-wide observability
that aggregates across cells. A tested, automated upgrade pipeline. Tenant context must still
exist in application code, because the control plane spans tenants and non-production
environments co-locate them.

The response to the cost of this decision is **automation, never weakened isolation.** Any
proposal to co-locate tenant data as a cost measure is rejected on the grounds recorded here.

## Revisit if

A tenant tier emerges — a small fintech or an embedded-finance client — whose economics cannot
support a dedicated cell, *and* whose regulatory obligations genuinely permit weaker isolation.
That would be a new ADR defining a distinct, clearly-labelled tier with its own contractual
terms. It would not change the model for banks.
