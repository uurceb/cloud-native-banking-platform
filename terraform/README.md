# /terraform — Infrastructure as Code

Everything below Kubernetes: clusters, node pools, managed PostgreSQL, networking, DNS, object
storage and key management. Everything above Kubernetes is ArgoCD's — see
[`/kubernetes`](../kubernetes/).

```
/terraform
├── modules/
│   ├── tenant-cell/      One module instantiation = one complete cell
│   ├── control-plane/
│   └── shared-services/
└── environments/
    ├── control-plane/
    └── tenants/<tenant>/{dev,test,prod}/
```

## The tenant-cell module is what makes the tenancy model affordable

Cell-per-tenant isolation ([ADR-0005](../docs/adr/0005-tenant-isolation-model.md)) is the
platform's largest operational cost. The stated answer to that cost is **automation, never
weakened isolation** — and this module is that answer in concrete form.

A new bank is a module instantiation plus a values file. If provisioning a cell ever requires
manual steps, the tenancy model becomes economically unviable, so keeping it fully templated is
not a nicety.

## Rules

**Separate state file per tenant.** One tenant's `terraform apply` must not be able to lock,
corrupt or affect another's. State is remote, locked and encrypted.

**Plan output is reviewed in the pull request.** Applied only after merge. Nobody applies from a
laptop against production.

**No secrets in state or in variables files.** Generated credentials go directly into Vault;
Terraform holds the reference, not the value. Terraform state is not a secure store — it is
frequently readable by more people than expected.

**Region follows residency.** A tenant's cell is provisioned in the region its data residency
obligations require. This is why residency is a deployment property rather than something the
application must enforce.

**Destroy is guarded.** A tenant cell's destruction is part of the offboarding lifecycle
([multi-tenancy](../docs/architecture/04-multi-tenancy.md)) and follows data export and the
retention clock. It is never a convenience operation.

## Status

Empty. See [deployment architecture](../docs/architecture/12-deployment-architecture.md).
