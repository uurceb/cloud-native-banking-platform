# ADR-0015 — GitOps with ArgoCD

- **Status:** Accepted
- **Date:** 2026-08-01
- **Deciders:** Chief Software Architect, Operations, Compliance
- **Related:** [deployment architecture](../architecture/12-deployment-architecture.md), [ADR-0005](0005-tenant-isolation-model.md)

## Context

Cell-per-tenant isolation ([ADR-0005](0005-tenant-isolation-model.md)) produces many clusters,
each running the same services at potentially different versions, with per-tenant configuration.
Deploying to them by pushing from CI does not scale operationally and does not produce a
trustworthy record of what is running where.

There is also a regulatory dimension. A bank's supervisor will ask: what changed in production
last quarter, who approved each change, and can you prove nothing else changed? Answering that
requires an authenticated, reviewed, complete and tamper-evident change record.

## Decision

**Git is the source of truth for deployed state. ArgoCD reconciles clusters toward it.**

Nobody runs `kubectl apply` or `helm upgrade` against production. A production change is a
reviewed, merged commit to an environment repository. ArgoCD detects the change and applies it,
and reverts any manual drift it finds.

CI builds, tests, scans and signs an image, then bumps the image **digest** in the environment
repository. Promotion between environments is a digest bump, so the artefact reaching production
is bit-for-bit the one that was tested.

Terraform provisions everything below Kubernetes; ArgoCD manages everything above it.

## Alternatives considered

**Push-based CD from the pipeline** (CI runs `helm upgrade`). Conventional and simple. Rejected
for three reasons: CI needs credentials to every production cluster, which is a large and
attractive attack surface; there is no continuous guarantee that the cluster still matches what
was deployed, since manual changes go undetected; and reconstructing "what is running in tenant
X" means reading pipeline history rather than a single declarative source.

**Flux instead of ArgoCD.** A close call — both are mature CNCF projects implementing the same
model, and either would satisfy this decision. ArgoCD chosen for its UI and application-set
capability, which matter concretely when operating many similar cells: seeing sync status across
the fleet at a glance, and generating per-tenant applications from a template. Flux's design is
arguably cleaner; the operator experience at N cells decided it.

**Manual deployment with runbooks.** Rejected — does not scale past a handful of cells, and
manual steps are where mistakes happen at 02:00.

**A commercial deployment platform.** Rejected: additional cost and dependency for capabilities
ArgoCD provides, and the multi-cluster model here is unusual enough that a general-purpose
product would need substantial adaptation anyway.

## Consequences

**Easier:** the complete change history of production is `git log` — authenticated, reviewed,
attributable, and answering the regulator's question directly. Rollback is `git revert`. Drift is
detected and corrected automatically. Adding a tenant cell is adding a directory. No cluster
credentials in CI. Fleet state is visible in one place.

**Harder:** an additional system to operate, and ArgoCD itself becomes critical infrastructure
(though not on the request path — cells keep serving if it is down). Secrets cannot be stored in
git, so a separate mechanism is mandatory rather than convenient. Emergency changes still go
through git, which adds minutes to an incident — this is a real cost, accepted deliberately,
because the alternative is an undocumented production change made under pressure.

**Now required:** secrets come from Vault via an operator or CSI driver — never from git, not
even encrypted, because an encrypted secret in git is a secret with a key-management problem
attached. The environment repository has stricter review requirements than the source
repository, since a merge there changes production. ArgoCD ApplicationSets generate per-tenant
applications from a template, so a new cell does not mean hand-written manifests. An emergency
change procedure exists, still through git, with expedited review and mandatory post-incident
documentation. ArgoCD's own configuration is itself managed in git.

## Revisit if

ArgoCD's operational burden at scale exceeds what it saves, or reconciliation latency becomes a
constraint during incident response. Neither would change the GitOps model itself — only the
tool implementing it.
