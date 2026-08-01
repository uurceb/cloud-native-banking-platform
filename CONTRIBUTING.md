# Contributing

## The order of work

Design is written before code is written. This is not ceremony — it is how a platform stays
coherent across many contributors and many years.

```mermaid
graph LR
    A[Problem] --> B{Changes architecture?}
    B -->|No| E[Implement]
    B -->|Yes| C[RFC]
    C --> D[ADR accepted]
    D --> E
    E --> F[Docs + tests updated]
    F --> G[Review]
    G --> H[Merge]
```

**Changes architecture** means any of: a new bounded context or service; a new extension point;
a change to a published contract; a new datastore or piece of infrastructure; a change to the
tenancy, security, or migration model; or anything that a future maintainer would be surprised
to discover was decided in a pull request.

If you are unsure whether something needs an RFC, it needs an RFC. The cost of writing one is
an afternoon. The cost of an unrecorded architectural decision is measured in years.

## Before you write code

Confirm the change belongs in the platform at all. Run it through this gate:

1. **Can it be configuration?** Then it is configuration.
2. **Can it be a feature flag or a licensed feature?** Then it is that.
3. **Can it be a policy or a workflow?** Then it is that.
4. **Can it be a plugin against an existing extension point?** Then it is a plugin.
5. **Does it need a new extension point?** Then design that extension point generically, for
   every bank, and write the ADR.
6. **Only now** may it be a change to platform behaviour.

A requirement that arrived from one bank and is implemented as a branch in platform code is a
defect, regardless of how well it is written. See the platform-first rule in the
[README](README.md).

## What a feature must ship with

Every feature carries its documentation. The full list is in the
[feature documentation checklist](docs/templates/feature-documentation-checklist.md): architecture
note, sequence diagram, C4 view, ADR if applicable, API contract, domain model, deployment
impact, operational notes, runbook.

Code with no documentation does not merge. Documentation that describes code that does not exist
is marked `Draft`.

## Testing expectations

A change is complete when the layers it touches are covered. See the
[testing strategy](docs/architecture/13-testing-strategy.md) for what each layer means and when
it is required.

Unit tests for domain logic. Integration tests against real infrastructure via Testcontainers,
never mocks-of-the-database. Contract tests for anything published to another context or to a
bank. Architecture tests for layering and dependency rules — these fail the build, they are not
advisory. Performance, security and chaos tests according to the risk of what changed.

## Commits and branches

Branch from the default branch. Keep one logical change per pull request; a pull request that
does two unrelated things gets reviewed badly on both.

Commit messages explain **why**, not what — the diff already says what. Reference the ADR or RFC
when the commit implements one.

## Code standards

Explicit over clever. Composition over inheritance. An abstraction earns its place by having at
least two real implementations or by isolating a genuine boundary — speculative interfaces
"for flexibility" are removed in review.

Comments state constraints the code cannot express: an invariant, a regulatory requirement, a
reason a slower approach was chosen deliberately. Comments that restate the next line are noise.

Money is never a `double`. Domain rules never live in a controller. A service never reaches into
another service's database. These are not preferences.
