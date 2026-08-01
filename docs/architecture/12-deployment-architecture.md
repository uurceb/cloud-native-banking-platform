# 12 — Deployment Architecture

Status: **Accepted** · Decision record: [ADR-0015](../adr/0015-gitops-with-argocd.md)

## GitOps

Git is the source of truth for what runs. ArgoCD reconciles the cluster toward it.

Nobody runs `kubectl apply` against production. Nobody runs `helm upgrade` by hand. A change to
production is a reviewed, merged commit — which means every change is authenticated, reviewed,
audited and revertible by construction, without building any of that machinery separately.

For a regulated platform this is not a convenience. "Show me every change made to production
last quarter, who approved it, and prove nothing else changed" is a question a regulator will
ask, and git log answers it.

```mermaid
graph LR
    DEV[Merge to main] --> CI[CI: build · test · scan · sign]
    CI --> IMG[(Signed image<br/>in registry)]
    CI --> BUMP[Bump image digest<br/>in env repo]
    BUMP --> ENV[(Environment repo<br/>desired state)]
    ENV --> ARGO[ArgoCD]
    ARGO --> CLUSTER[Tenant cell]
    CLUSTER -.->|drift detected| ARGO
```

Drift is corrected automatically. If someone changes a live resource by hand, ArgoCD reverts it
— which is the intended behaviour, and it is how the git repository stays truthful.

## Cell topology

```mermaid
graph TB
    subgraph MGMT["Management Cluster"]
        ARGO[ArgoCD]
        TE[Tenant Engine]
        FE[Feature & Licence Engine]
        REG[Plugin Registry]
        OBS[Fleet observability]
    end

    subgraph CELLA["Tenant Cell — Bank A · eu-west"]
        AI[Ingress] --> AG[Gateway]
        AG --> AS[Services]
        AS --> AD[(Postgres · Redis · RabbitMQ)]
        AV[Vault namespace]
        AK[Keycloak realm]
        AC[OTel Collector]
    end

    subgraph CELLB["Tenant Cell — Bank B · us-east"]
        BI[Ingress] --> BG[Gateway]
        BG --> BS[Services]
        BS --> BD[(Postgres · Redis · RabbitMQ)]
        BV[Vault namespace]
        BK[Keycloak realm]
        BC[OTel Collector]
    end

    ARGO -.->|reconcile| CELLA
    ARGO -.->|reconcile| CELLB
```

Cells are independent. A cell is placed in the region its tenant's data residency requires. A
failure in one cell — cluster, database, or a bad deployment — affects exactly one bank.

The management cluster reconciles cells but is not in their request path. If it is entirely
down, every cell keeps serving traffic. See [system context](01-system-context.md).

## Environments

Each tenant has its own environment chain: `dev` → `test` → `prod`. Same charts, same images,
different values.

Promotion is a digest bump in the environment repository, so the artefact that reaches
production is **bit-for-bit the one that was tested**. Rebuilding per environment would mean
production runs something that was never tested, however identical the source.

Per-tenant version pinning is deliberate. Banks do not accept a shared upgrade schedule, and
each tenant's chain moves at its own pace within a supported version window.

## Helm chart structure

```
/helm
├── charts/
│   ├── platform-service/     Library chart — every service shares it
│   ├── tenant-cell/          Umbrella: all services + infrastructure for one cell
│   ├── control-plane/
│   └── plugin-host/
└── values/
    ├── defaults.yaml
    └── tenants/
        ├── bank-a/{dev,test,prod}.yaml
        └── bank-b/{dev,test,prod}.yaml
```

`platform-service` is a library chart defining what every service gets: deployment, service,
probes matching the [service blueprint](03-service-blueprint.md), HPA, PDB, network policy,
service account, OTel wiring, Vault injection. A service chart supplies its name, image and
resource profile, and inherits correct-by-default operational configuration.

The alternative — each service maintaining its own full chart — guarantees they will drift, and
the drift will be discovered during an incident.

## Deployment strategy

**Rolling update by default**, with a `PodDisruptionBudget` and readiness gating. Combined with
expand/contract migrations (see [data architecture](07-data-architecture.md)), this gives
zero-downtime deployment for the common case.

**Blue/green for the gateway**, because routing configuration errors are immediately
customer-visible and instant reversal matters more than resource efficiency.

**Canary for high-risk services** — payments in particular. A percentage of traffic to the new
version, automated analysis of error rate and latency against the baseline, automatic rollback
on regression.

**Feature flags decouple deploy from release.** Code ships dark, is enabled progressively per
tenant and segment, and is disabled by flag rather than by rollback when something is wrong.
This is the same mechanism the strangler cutover uses — see
[migration strategy](11-migration-strategy.md) — and having one mechanism for both is
deliberate.

## Database migrations in the pipeline

```mermaid
graph LR
    A[Pre-deploy:<br/>backup + verify] --> B[Apply idempotent<br/>SQL script]
    B --> C{Success?}
    C -->|no| D[Halt.<br/>Deployment does not proceed]
    C -->|yes| E[Deploy application]
    E --> F[Smoke tests]
    F --> G{Pass?}
    G -->|no| H[Rollback app;<br/>schema is backward compatible]
    G -->|yes| I[Complete]
```

The application rollback at step H works without a schema rollback **because expand/contract
guarantees the schema is compatible with the previous application version**. A schema rollback
under load is dangerous and slow; designing so it is not needed is the safer path.

## Infrastructure as code

Terraform provisions everything below Kubernetes: clusters, node pools, managed PostgreSQL,
networking, DNS, object storage, KMS.

```
/terraform
├── modules/
│   ├── tenant-cell/       One module = one complete cell
│   ├── control-plane/
│   └── shared-services/
└── environments/
    ├── control-plane/
    └── tenants/bank-a/{dev,test,prod}/
```

A new tenant cell is a module instantiation with a values file. Provisioning is templated end to
end — this is what makes cell-per-tenant economically viable, and it is the direct answer to the
operational cost that isolation imposes. See [ADR-0005](../adr/0005-tenant-isolation-model.md).

State is remote, locked, and encrypted, with a separate state file per tenant so that one
tenant's operation cannot lock or damage another's.

## Resilience

| Concern | Approach |
| --- | --- |
| Pod failure | Multiple replicas, PDB, anti-affinity across nodes |
| Node failure | Multi-AZ node pools, automatic rescheduling |
| Zone failure | Multi-AZ by default; database with a standby in another zone |
| Region failure | Warm standby for tier-1 tenants; RPO and RTO agreed contractually |
| Database failure | Automated failover, PITR, restores tested on a schedule |
| Broker failure | Clustered, quorum queues, durable messages |
| Dependency failure | Circuit breakers, timeouts, bulkheads, declared degradation |

**Backups are only real if restores are tested.** Restore drills are scheduled, and a backup
whose restore has not been exercised recently is treated as absent.

## Capacity and cost

Cell-per-tenant is the platform's largest cost driver. It is managed without weakening
isolation:

- Right-sized resource profiles per tenant tier, rather than one generous default.
- Horizontal autoscaling on real signals — request rate and queue depth, not CPU alone.
- Non-production cells scale to near zero outside working hours.
- Spot or preemptible capacity for stateless workloads in non-production.
- Cost attributed per tenant, visibly, so the economics of each tenant are known rather than
  averaged.

The lever we never pull is co-locating tenant data. Every other lever is available.
