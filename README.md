# Cloud Native Banking Platform

A cloud-native **banking modernization platform**.

Its purpose is to let a bank move off a legacy core banking system **incrementally**, keeping
the legacy system running and authoritative until each capability has been proven on the new
platform. There is no big-bang cutover in this architecture, by design.

The platform targets five deployment shapes from one shared codebase:

| Shape | What it means here |
| --- | --- |
| Traditional bank | Legacy core still authoritative; platform strangles it capability by capability |
| Digital bank | Platform is the core from day one; no legacy adapters engaged |
| Fintech | A subset of contexts (e.g. accounts + payments) with heavy plugin customisation |
| Banking-as-a-Service | One tenant serves many downstream brands through the tenant and feature engines |
| Embedded finance | Platform consumed purely through APIs and the SDK by a non-bank host product |

---

## The one rule that shapes everything

**Platform first, bank second.**

The platform owns lifecycle, deployment, architecture, security, observability and plugin
loading. A bank owns its configuration, integrations, plugins, workflows, branding and
business rules.

A bank never edits platform code. There are no bank-specific branches and no bank-specific
forks. When a bank needs different behaviour, the answer is always one of: configuration, a
feature flag, a policy, a workflow, or a plugin bound to a published extension point. If none
of those can express the requirement, the correct response is to add a **new extension point
to the platform** — generic, documented, and available to every bank — not a special case.

This rule is what makes a twenty-year maintenance horizon possible. Everything in
[`docs/architecture`](docs/architecture/) exists to protect it.

---

## Architecture at a glance

The system splits into a **control plane** and any number of isolated **tenant data planes**.

```mermaid
graph TB
    subgraph CP["Control Plane — operated by the platform team"]
        TEN[Tenant Engine]
        FEAT[Feature & License Engine]
        REG[Plugin Registry]
        GITOPS[GitOps / ArgoCD]
    end

    subgraph T1["Tenant Cell — Bank A (own cluster)"]
        A1[Banking Services]
        A2[(PostgreSQL)]
        A3[(Redis)]
        A4[[RabbitMQ]]
    end

    subgraph T2["Tenant Cell — Bank B (own cluster)"]
        B1[Banking Services]
        B2[(PostgreSQL)]
        B3[(Redis)]
        B4[[RabbitMQ]]
    end

    CP -. desired state, never customer data .-> T1
    CP -. desired state, never customer data .-> T2
```

The control plane describes *what should exist*. It never holds customer data and is never in
the request path of a banking transaction. If the control plane is down, every bank keeps
transacting. See [ADR-0005](docs/adr/0005-tenant-isolation-model.md).

---

## Repository layout

This is a monorepo. One version of the truth, one atomic commit per cross-cutting change.
See [ADR-0002](docs/adr/0002-monorepo-strategy.md).

```
/docs         Architecture, ADRs, RFCs, runbooks — the source of truth for design
/src          Platform services, organised by bounded context
/platform     Cross-cutting platform kernel: tenancy, features, plugin host, observability
/sdk          Public contracts consumed by banks: plugin SDK and developer SDK
/samples      Reference plugins and reference integrations
/helm         Helm charts for services and tenant cells
/kubernetes   Environment overlays and cluster-level manifests
/terraform    Cloud infrastructure: clusters, managed data stores, networking
/diagrams     Diagram sources (Mermaid / Structurizr) rendered into the docs
/.github      CI/CD workflows, templates, automation
```

---

## Start here

| If you are… | Read |
| --- | --- |
| New to the project | [Architecture overview](docs/architecture/README.md), then the [glossary](docs/glossary.md) |
| Designing a feature | [Feature documentation checklist](docs/templates/feature-documentation-checklist.md) |
| Building a bank plugin | [Plugin architecture](docs/architecture/05-plugin-architecture.md) |
| Planning a migration | [Migration strategy](docs/architecture/11-migration-strategy.md) |
| Looking for why | [Architecture Decision Records](docs/adr/README.md) |
| Proposing a change | [RFC process](docs/rfc/README.md) |
| On call | [Runbook template](docs/operations/runbook-template.md) |

---

## Project status

**Phase: architecture definition.** The documentation baseline is being established before
implementation begins. `/src`, `/platform` and `/sdk` are intentionally empty — code lands
only after the design that governs it is written down and its ADR is accepted.

See [CONTRIBUTING.md](CONTRIBUTING.md) for how design and code move through this repository.
