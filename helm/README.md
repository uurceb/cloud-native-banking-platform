# /helm — Helm Charts

```
/helm
├── charts/
│   ├── platform-service/   Library chart — every service inherits it
│   ├── tenant-cell/        Umbrella chart: one complete cell
│   ├── control-plane/
│   └── plugin-host/
└── values/
    ├── defaults.yaml
    └── tenants/<tenant>/{dev,test,prod}.yaml
```

## The library chart is the important part

`platform-service` defines what every service gets: deployment, service, liveness/readiness/
startup probes matching the
[service blueprint](../docs/architecture/03-service-blueprint.md), horizontal pod autoscaler,
pod disruption budget, network policy, service account, OpenTelemetry configuration and Vault
injection.

A service chart supplies its name, image and resource profile. It inherits correct-by-default
operational configuration.

The alternative — every service maintaining a full chart — guarantees drift, and the drift is
discovered during an incident when one service turns out to have no pod disruption budget or a
liveness probe that checks the database.

## Rules

**No secrets in values files.** Not plaintext, not encrypted. Secrets come from Vault at runtime
via the operator or CSI driver. An encrypted secret in git is a secret with a key-management
problem attached — see [ADR-0015](../docs/adr/0015-gitops-with-argocd.md).

**Images are pinned by digest, not by tag.** A tag can be repointed; a digest cannot. Promotion
between environments is a digest bump, which is what guarantees production runs the artefact that
was tested.

**Charts are versioned and linted in CI**, and rendered output is diffed in review — because a
values change with a non-obvious effect on rendered manifests is exactly the change that needs to
be seen before it merges.

**No `helm upgrade` by hand.** ArgoCD applies charts from git. A manual upgrade will be reverted,
and in the meantime the cluster and git disagree.

## Status

Empty. Charts arrive with the services they deploy.
