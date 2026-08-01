# 04 — Multi-Tenancy

Status: **Accepted** · Decision record: [ADR-0005](../adr/0005-tenant-isolation-model.md)

## The model: one cell per tenant

A tenant is a bank. Each bank gets a **cell** — a complete, isolated runtime:

| Resource | Isolation |
| --- | --- |
| Kubernetes cluster (or hard-isolated namespace with dedicated nodes) | Per tenant |
| PostgreSQL | Per tenant, schema per service inside it |
| Redis | Per tenant |
| RabbitMQ | Per tenant |
| Vault namespace and secrets | Per tenant |
| Object storage | Per tenant |
| Keycloak realm | Per tenant |
| Encryption keys | Per tenant |

**Shared:** source code, container images, Helm charts, the control plane.
**Not shared:** anything containing or touching a bank's data.

There is no `TenantId` column discriminating customer data in a shared table. There is no shared
database with row-level security. Those models are common in SaaS and they are wrong here.

## Why not a cheaper model

The alternatives are well understood and were rejected deliberately.

**Shared database with a tenant discriminator column.** Cheapest to run, and one missing
`WHERE TenantId = @t` leaks one bank's customer data to another. In banking that is a
notifiable breach, a regulatory action, and the end of the platform's commercial life. The
mitigations — row-level security, query interceptors, review discipline — are all defence
against a class of bug that should be *structurally impossible*. Rejected.

**Shared cluster, database per tenant.** Removes the data-leak class, keeps a shared control
and network path. Rejected because it does not satisfy typical banking regulatory expectations
around infrastructure isolation and data residency, and a noisy tenant still degrades others.

**Cell per tenant.** Expensive, operationally heavy, and correct. A bug in tenant isolation
requires a Kubernetes-level or cloud-account-level failure rather than a forgotten predicate.
The blast radius of any incident is one bank. Data residency is satisfied by placing the cell in
the required region. Per-tenant upgrade cadence becomes possible, which banks require — they do
not accept "everyone upgrades on Tuesday".

The cost is real: N clusters to run, N upgrade paths, N monitoring targets. The answer to that
cost is **automation** — GitOps, templated cells, one-command provisioning — not weakened
isolation. See [deployment architecture](12-deployment-architecture.md).

## Tenant context still exists in code

Isolation at the infrastructure level does not remove the need for tenant awareness in the
application. Three reasons:

1. The control plane spans tenants by definition.
2. Development and test environments co-locate tenants for cost reasons; code must be correct
   there too.
3. Logs, metrics and traces need tenant attribution to be operable at all.

So `TenantContext` is ambient, resolved once at the edge, and flows through everything:

```mermaid
sequenceDiagram
    participant R as Request
    participant E as Edge Gateway
    participant M as Tenant Middleware
    participant A as Application
    participant O as Outbound

    R->>E: request with token
    E->>E: resolve tenant from token claim + host
    E->>M: X-Tenant-Id + trace baggage
    M->>M: build TenantContext (id, features, config)
    M->>A: ambient context via AsyncLocal
    A->>O: propagate on every outbound call,<br/>log line, metric, span
```

The rule: **tenant identity is never a parameter passed by hand.** Parameters get forgotten. It
is resolved once, at the boundary, and carried automatically. Any code path that can construct a
data access without a resolved tenant context fails an architecture test.

## What the control plane holds

Only tenant metadata. Never customer data.

```mermaid
erDiagram
    TENANT ||--o{ TENANT_ENVIRONMENT : has
    TENANT ||--o{ TENANT_LICENCE : holds
    TENANT ||--o{ TENANT_PLUGIN : installs
    TENANT ||--o{ TENANT_CONFIG : defines

    TENANT {
        uuid id
        string legal_name
        string region
        string tier
        string status
    }
    TENANT_ENVIRONMENT {
        uuid id
        string kind "dev|test|prod"
        string cluster_ref
        string platform_version
    }
    TENANT_LICENCE {
        string feature_code
        date valid_from
        date valid_to
        jsonb limits
    }
    TENANT_PLUGIN {
        string plugin_id
        string version
        string digest
        string status
    }
```

If an engineer ever needs customer data in the control plane to implement something, the design
is wrong and needs escalating rather than working around.

## Tenant lifecycle

```mermaid
stateDiagram-v2
    [*] --> Requested
    Requested --> Provisioning: approved
    Provisioning --> Active: cell healthy, smoke tests pass
    Provisioning --> Failed: rollback, resources destroyed
    Active --> Suspended: non-payment / regulatory hold
    Suspended --> Active: restored
    Active --> Offboarding: contract ends
    Offboarding --> Archived: data exported, retention clock starts
    Archived --> [*]: retention expired, keys destroyed
    Failed --> [*]
```

Two properties of this lifecycle are load-bearing.

**Provisioning is declarative.** The tenant engine writes desired state to a git repository;
ArgoCD reconciles it. Nothing is provisioned by an imperative script against a live cluster,
because that is not reproducible and cannot be reviewed.

**Offboarding is not deletion.** A bank leaving still has regulatory retention obligations,
often five to ten years. `Archived` means data is exported in an agreed format, the cell is torn
down, and the retained archive is held encrypted until the retention clock expires — at which
point destroying the tenant's encryption keys renders it unrecoverable. Crypto-shredding is the
deletion mechanism, because it is provable.

## Features, licences and configuration

Three distinct concepts, frequently conflated, kept separate here:

**Licensed feature** — contractual entitlement. Owned by the control plane. A bank cannot switch
one on for itself.

**Feature flag** — operational switch for platform behaviour, scoped per tenant, role, user or
percentage. Used for progressive rollout, kill switches and strangler cutover.

**Configuration** — a bank's own settings: limits, currencies, cut-off times, branding,
workflows. The bank owns these entirely.

Resolution order, evaluated per request:

```
licensed?  →  no  →  feature unavailable (403, and it is not the bank's to change)
   ↓ yes
flag on for this tenant / role / user?  →  no  →  unavailable
   ↓ yes
tenant configuration supplies the parameters
   ↓
plugin, if bound to this extension point, may further constrain
```

A plugin may never *widen* what a licence permits — only narrow it. A bank can make its own
rules stricter, never looser than its contract. This is enforced in the platform, since the
plugin is bank-authored code and cannot be trusted to enforce it on itself.

Entitlements are pushed to the cell and cached locally with a long TTL, so evaluation is local
and the control plane is never in the request path.
