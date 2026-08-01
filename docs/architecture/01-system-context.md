# 01 — System Context

Status: **Accepted** · C4 Levels 1 and 2

## Level 1 — System context

Who uses the platform and what it depends on.

```mermaid
graph TB
    subgraph Users
        RETAIL[Retail Customer<br/>via bank's own channels]
        STAFF[Bank Staff<br/>branch, back office, ops]
        DEV[Bank Developer<br/>builds plugins & integrations]
        OPS[Platform Operator<br/>runs the platform]
    end

    PLATFORM[["<b>Cloud Native Banking Platform</b><br/>Core banking capabilities,<br/>multi-tenant, plugin-extensible"]]

    subgraph External
        LEGACY[(Legacy Core Banking<br/>mainframe / vendor core)]
        SCHEMES[Payment Schemes<br/>SEPA · SWIFT · ACH · Cards]
        BUREAU[Credit Bureau<br/>& KYC providers]
        REG[Regulatory Reporting]
        SANCT[Sanctions & AML<br/>screening providers]
    end

    RETAIL -->|via bank channel apps| PLATFORM
    STAFF --> PLATFORM
    DEV -->|plugins via SDK| PLATFORM
    OPS -->|GitOps, control plane| PLATFORM

    PLATFORM <-->|strangler fig:<br/>ACL, CDC, dual-write| LEGACY
    PLATFORM <-->|scheme adapters| SCHEMES
    PLATFORM --> BUREAU
    PLATFORM --> REG
    PLATFORM --> SANCT
```

Two things in this diagram carry weight.

**The platform does not own the customer channel.** There is no retail mobile app in this
repository. Banks bring their own channels, or embed the platform in a host product. The
platform's user-facing surface is its API and its SDK. This is what makes embedded finance and
Banking-as-a-Service work from the same codebase.

**The relationship with legacy is bidirectional and long-lived.** It is not an import job. For
the duration of a modernization programme — years, typically — data and control flow both ways.
See [migration strategy](11-migration-strategy.md).

## Level 2 — Containers

The split between control plane and tenant data plane is the most important structural decision
in the system.

```mermaid
graph TB
    subgraph CONTROL["Control Plane — one, operated by platform team"]
        direction LR
        TENANT[Tenant Engine<br/>provisioning, lifecycle]
        FEATURE[Feature & Licence Engine<br/>entitlements, flags]
        PLUGREG[Plugin Registry<br/>signed artefacts, versions]
        ARGO[ArgoCD<br/>GitOps reconciliation]
        CTLDB[(Control Plane DB<br/>tenant metadata only)]
    end

    subgraph CELL["Tenant Cell — one per bank, fully isolated"]
        direction TB
        EDGE[Edge Gateway · YARP<br/>routing, auth, rate limit,<br/>strangler routing rules]

        subgraph SVC["Banking Services"]
            direction LR
            CUST[Customer]
            ACCT[Account]
            LEDG[Ledger]
            PAY[Payments]
            CARD[Cards]
            LOAN[Lending]
            WF[Workflow]
            NOTIF[Notification]
            AUDIT[Audit]
            REPORT[Reporting]
            MIG[Migration &<br/>Reconciliation]
        end

        PLUGHOST[Plugin Host<br/>isolated execution]

        subgraph DATA["Tenant-owned infrastructure"]
            direction LR
            PG[(PostgreSQL<br/>schema per service)]
            REDIS[(Redis)]
            MQ[[RabbitMQ]]
            VAULT[Vault]
            BLOB[(Object Storage)]
        end
    end

    KC[Keycloak<br/>tenant realm]

    CONTROL -.->|desired state<br/>no customer data| CELL
    EDGE --> SVC
    SVC --> PLUGHOST
    SVC --> DATA
    EDGE --> KC
    SVC --> KC
```

### Container responsibilities

| Container | Owns | Notes |
| --- | --- | --- |
| **Edge Gateway** (YARP) | Ingress, authentication, rate limiting, tenant routing, **strangler routing** | The strangler routing rules live here: per capability, per customer segment, send traffic to platform or legacy. This is the cutover control surface. [ADR-0013](../adr/0013-yarp-edge-gateway.md) |
| **Banking services** | One bounded context each, with its own schema | See [domain model](02-domain-model.md) |
| **Plugin Host** | Executing bank-authored plugins under isolation, quotas and timeouts | Separate container so a hostile or slow plugin cannot take a banking service with it. [ADR-0006](../adr/0006-plugin-execution-model.md) |
| **Tenant Engine** | Provisioning and lifecycle of cells | Control plane. Emits desired state to git; ArgoCD applies it. |
| **Feature & Licence Engine** | What a tenant is entitled to and what is switched on | Entitlements are pushed to the cell and cached; the cell keeps working if the control plane is unreachable. |
| **Plugin Registry** | Signed plugin artefacts and their version metadata | Cells pull from it; it never pushes into a cell. |
| **Keycloak** | Identity, per-tenant realm | OIDC/OAuth2. [ADR-0011](../adr/0011-identity-with-keycloak.md) |

### The control plane is not in the critical path

This is a deliberate and load-bearing property. If the control plane is entirely down:

- Every tenant cell continues to process payments, transfers, card authorisations — everything.
- Feature entitlements continue to resolve, from the cell's local cache.
- What stops: provisioning new tenants, changing entitlements, publishing new plugin versions.

The failure mode of the platform's management layer must never be an outage of a bank. Any
design that puts a synchronous control plane call in a transaction path is rejected on those
grounds alone.

### Why the plugin host is its own container

Running bank code in-process with a banking service would be simpler. It is rejected because a
plugin is code the platform team did not write, cannot fully review, and cannot trust to
terminate. In-process, an infinite loop or a memory leak in one bank's fraud plugin degrades
that bank's payment service. Out-of-process, it degrades a plugin host pod that Kubernetes
restarts, while payments continue on a degraded-but-defined path.

The full reasoning, including the in-process option we retain for vetted first-party plugins,
is in [ADR-0006](../adr/0006-plugin-execution-model.md).

## Request path — a transfer, end to end

```mermaid
sequenceDiagram
    autonumber
    participant C as Bank Channel
    participant E as Edge Gateway
    participant P as Payments
    participant PH as Plugin Host
    participant L as Ledger
    participant B as Broker
    participant N as Notification

    C->>E: POST /transfers (Idempotency-Key, Bearer)
    E->>E: validate token, resolve tenant, check strangler route
    E->>P: forward with tenant + correlation context

    P->>P: idempotency check — replay returns prior result
    P->>PH: TransferValidation extension point
    PH-->>P: allow / deny / require approval
    Note over PH: timeout + circuit breaker;<br/>failure policy is configured per tenant

    alt requires approval
        P->>B: TransferApprovalRequested
        Note over P: returns 202 — saga continues<br/>on workflow completion
    else straight-through
        P->>L: post journal entry (debits = credits)
        L-->>P: entry id, booked
        P->>P: write outbox row in same transaction
        P-->>C: 201 Created
        P->>B: TransferCompleted (from outbox)
        B->>N: notify
    end
```

Steps 3 and 9 are the two that make this safe: the idempotency check makes redelivery harmless,
and writing the outbox row inside the ledger transaction makes "money moved" and "event
published" atomic. Both are covered in [ADR-0007](../adr/0007-transactional-outbox.md) and
[ADR-0016](../adr/0016-api-idempotency-and-versioning.md).
