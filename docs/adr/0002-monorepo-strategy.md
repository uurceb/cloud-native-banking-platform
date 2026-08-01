# ADR-0002 — Monorepo

- **Status:** Accepted
- **Date:** 2026-08-01
- **Deciders:** Chief Software Architect

## Context

The platform comprises a dozen services, a plugin SDK, a developer SDK, Helm charts, Kubernetes
manifests, Terraform modules, sample plugins and documentation. These are not independent
products: a change to an extension point touches the SDK, the platform service that invokes it,
the sample plugin, the contract tests and the documentation.

The question is whether these live in one repository or many.

## Decision

One repository, structured as described in the [README](../../README.md).

A change that spans services, SDK, infrastructure and documentation is **one commit and one
pull request**, reviewed as a unit.

## Alternatives considered

**Repository per service.** Conventional for microservices, and it gives each service
independent versioning and access control. Rejected because it makes cross-cutting change
expensive: a new extension point becomes five coordinated pull requests across five
repositories, merged in an order that must be remembered, with a window during which the
repositories are mutually inconsistent. In practice teams respond by batching changes and
merging less often, which is the opposite of what we want.

It also makes a consistent architecture very hard to hold. Architecture tests, shared templates
and layering rules have to be replicated and inevitably drift.

**Repository per bounded context group** (core banking, platform, infrastructure). A middle
position that keeps most changes within one repository. Rejected because the boundaries between
those groups are exactly where the coordination is hardest — SDK and platform, or service and
Helm chart — so it retains the cost without much of the benefit.

**Monorepo — chosen.** One version of the truth, atomic cross-cutting change, one place for
shared tooling and architecture tests.

## Consequences

**Easier:** atomic cross-cutting changes; a single source of truth for shared contracts; uniform
tooling, linting and architecture rules; refactoring across service boundaries; new contributors
finding things.

**Harder:** CI must be selective — building everything on every commit will not scale, so
path-based build filtering and dependency-aware pipelines are required from the start. Access
control is coarser: the repository cannot easily grant a team access to one service only, so we
rely on `CODEOWNERS` for review enforcement rather than on repository permissions. Repository
size grows over twenty years and will eventually need attention (shallow clones, sparse
checkout).

**Now required:** path-filtered CI so that a documentation change does not rebuild every
service; `CODEOWNERS` covering each top-level area; independent versioning of published
artefacts — the repository is shared, but the SDK and each service version separately, because
consumers depend on them separately.

## Revisit if

A single repository's CI or clone time becomes a genuine impediment that build tooling cannot
resolve, or if a regulatory requirement demands hard repository-level access separation that
`CODEOWNERS` cannot satisfy.

Note that a bank-specific repository is **never** a valid outcome of revisiting this. That would
be a fork, which the platform-first rule prohibits regardless of repository strategy.
