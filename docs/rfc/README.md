# RFC Process

An RFC is how a change gets discussed **before** it is decided. An ADR records a decision already
made; an RFC is the argument that produces it.

## When to write one

Any change that would require an ADR needs an RFC first: a new bounded context or service, a new
extension point, a change to a published contract, new infrastructure, or any change to the
tenancy, security or migration model.

Also write one when the problem is understood but the solution is not, and you want the design
argued out before anyone builds it. That is the RFC's most valuable use — it is much cheaper to
discard a design in review than an implementation.

Small, reversible, local changes do not need an RFC. If reverting it is a single pull request and
nothing outside the service notices, just build it.

## Lifecycle

```mermaid
graph LR
    D[Draft] --> R[In Review]
    R --> A[Accepted]
    R --> RJ[Rejected]
    R --> D
    A --> I[Implemented]
    A --> W[Withdrawn]
```

**Draft** — the author is still writing. Open a pull request early; a draft in the open attracts
useful objections sooner than a finished document does.

**In Review** — open for comment for a stated minimum period, at least five working days, so that
people in other timezones and on other work can actually participate. A review period short
enough to exclude people produces decisions that get relitigated later.

**Accepted** — consensus reached. **An accepted RFC that changes architecture produces an ADR**,
which is the durable artefact. The RFC keeps the discussion; the ADR keeps the decision.

**Rejected** — kept in the repository with the reasoning. A rejected RFC is genuinely valuable:
it stops the same idea being reproposed without new information, and it records what would have
to change for the answer to be different.

**Implemented** — the change is merged. The RFC is now history, and the ADR plus the architecture
documents are the current truth.

## Reaching a decision

Consensus, not unanimity. The goal is that every substantive objection has been heard and
answered — not that everyone prefers the outcome.

When consensus does not emerge, the Chief Software Architect decides, and the RFC records both
the decision and the unresolved objection. An unresolved objection recorded honestly is worth
more than a false consensus, because it tells a future reader exactly where to look if the
decision turns out badly.

## Numbering

Sequential, four digits, assigned when the pull request opens: `0001-short-title.md`. RFC numbers
are independent of ADR numbers; an accepted RFC links to the ADR it produced.

Template: [0000-template.md](0000-template.md).
