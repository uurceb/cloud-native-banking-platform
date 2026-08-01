# ADR-0011 — Keycloak for identity, one realm per tenant

- **Status:** Accepted
- **Date:** 2026-08-01
- **Deciders:** Chief Software Architect, Security
- **Related:** [security architecture](../architecture/09-security-architecture.md), [ADR-0005](0005-tenant-isolation-model.md)

## Context

The platform must authenticate bank staff, bank customers acting through bank channels, service
identities, and third-party integrators — separately per tenant, with each bank's user directory,
federation configuration and password policy isolated from every other bank's.

Banks commonly require federation to their existing corporate identity provider (Active
Directory, Entra ID, an existing OIDC provider), MFA on staff and privileged operations, and
audit of authentication events. Some require identity infrastructure to remain within a specific
jurisdiction.

## Decision

**Keycloak, one realm per tenant**, deployed inside the tenant's cell.

- Human users: OIDC authorization code flow with PKCE. MFA for staff and privileged operations.
- Service identities: OAuth2 client credentials, combined with mTLS — the token asserts identity,
  the certificate proves it.
- Delegation: RFC 8693 token exchange, so a downstream service still sees the original user
  rather than acting with ambient authority.
- Integrators: client credentials, scoped per integration, rate-limited per client.
- Access tokens short-lived (minutes); refresh tokens rotate on use, with reuse of a rotated
  token invalidating the family.

Realm-per-tenant means a bank's users, roles, clients, federation and policy are isolated at the
identity layer exactly as they are at every other layer.

Authorisation is **not** delegated to Keycloak beyond coarse roles. Fine-grained decisions are
evaluated at the resource — see [security architecture](../architecture/09-security-architecture.md).

## Alternatives considered

**Build our own identity service.** Full control, no external dependency. Rejected firmly:
authentication is a solved problem where mistakes are catastrophic and subtle. Implementing OIDC,
token rotation with reuse detection, MFA enrolment, federation and account recovery correctly is
years of specialist work, and the result would be less scrutinised than a widely-deployed
implementation.

**Managed cloud identity** (Entra ID, Auth0, Cognito, Okta). Excellent products, no operational
burden. Rejected as the platform default on three grounds: per-tenant data residency cannot
always be satisfied; deploying inside the tenant's cell is not possible, which breaks the
isolation model in [ADR-0005](0005-tenant-isolation-model.md); and per-tenant licensing cost
scales badly across many tenants. A specific tenant may federate *to* one of these as an upstream
identity provider, which Keycloak supports natively — that is a different thing from depending
on it as the platform's identity layer.

**Keycloak, single realm with tenant claims.** Cheaper to operate — one Keycloak instance for
everyone. Rejected: it reintroduces exactly the shared-tenant-data risk that
[ADR-0005](0005-tenant-isolation-model.md) eliminates everywhere else, at the layer where a
mistake grants access rather than merely exposing data.

**Keycloak, realm per tenant — chosen.** Open source, mature, standards-compliant, deployable
inside a cell, and federation-capable so banks can plug in their own directory.

## Consequences

**Easier:** standards-based, so any OIDC-capable client works; banks federate their existing
directory without custom work; identity isolation matches infrastructure isolation; no per-user
licensing cost; deployable in any jurisdiction.

**Harder:** Keycloak is now infrastructure we operate, per tenant — upgrades, backups, high
availability, N instances. Keycloak upgrades occasionally carry breaking changes and need
testing per tenant. Realm configuration must be managed as code, not clicked through the admin
console, or it will drift and become unreproducible.

**Now required:** realm configuration as code, applied via GitOps like everything else
([ADR-0015](0015-gitops-with-argocd.md)). Keycloak included in the tenant cell Helm chart with
HA configuration. Authentication events forwarded to the audit service. A documented, tested
upgrade path. Token validation cached at the gateway so that Keycloak is not a per-request
dependency in the hot path.

## Revisit if

Operating N Keycloak instances proves to be a disproportionate share of operational load, and a
managed alternative appears that can be deployed within a tenant's jurisdiction and isolation
boundary.
