# Documentation

Documentation is the source of truth for this platform. Code implements what is written here;
where the two disagree, that is a defect in one of them and it gets resolved explicitly.

## Map

### Architecture

The architecture set is ordered. Read it top to bottom the first time — later documents assume
the vocabulary of earlier ones.

| # | Document | Answers |
| --- | --- | --- |
| — | [Overview & principles](architecture/README.md) | What are the non-negotiable rules and constraints? |
| 01 | [System context](architecture/01-system-context.md) | What is the system, who uses it, what does it talk to? |
| 02 | [Domain model](architecture/02-domain-model.md) | What are the bounded contexts and how do they relate? |
| 03 | [Service blueprint](architecture/03-service-blueprint.md) | How is one service built, internally? |
| 04 | [Multi-tenancy](architecture/04-multi-tenancy.md) | How are banks isolated from each other? |
| 05 | [Plugin architecture](architecture/05-plugin-architecture.md) | How do banks extend the platform without forking it? |
| 06 | [Event-driven architecture](architecture/06-event-driven-architecture.md) | How do contexts communicate? |
| 07 | [Data architecture](architecture/07-data-architecture.md) | How is state stored, migrated and kept correct? |
| 08 | [API design](architecture/08-api-design.md) | What contract do we offer, and how does it evolve? |
| 09 | [Security architecture](architecture/09-security-architecture.md) | How is zero trust actually implemented? |
| 10 | [Observability](architecture/10-observability.md) | How do we know what the system is doing? |
| 11 | [Migration strategy](architecture/11-migration-strategy.md) | How does a bank get from legacy to here? |
| 12 | [Deployment architecture](architecture/12-deployment-architecture.md) | How does it run in production? |
| 13 | [Testing strategy](architecture/13-testing-strategy.md) | How do we know it is correct? |

### Decisions and proposals

- **[Architecture Decision Records](adr/README.md)** — decisions already made, and why. Immutable once accepted; superseded rather than edited.
- **[RFCs](rfc/README.md)** — proposals still under discussion. An RFC that changes architecture produces an ADR when it is accepted.

### Reference

- **[Glossary](glossary.md)** — the ubiquitous language. Banking terms are precise; ambiguity here becomes bugs later.
- **[Feature documentation checklist](templates/feature-documentation-checklist.md)** — what a feature must ship with.
- **[Runbook template](operations/runbook-template.md)** — what an on-call engineer needs at 03:00.

## Conventions

**Diagrams are Mermaid, inline, in the document they explain.** They render on GitHub and in
review, they diff as text, and they cannot drift into a stale image file. Diagrams too large
for a Markdown fence live in [`/diagrams`](../diagrams/) and are linked, not embedded.

**Every architecture document states its tradeoffs.** A document that only describes the chosen
option is incomplete — the reader six years from now needs to know what was rejected and under
what assumptions, or they will re-litigate it badly.

**Documents carry a status.** `Draft`, `Accepted`, or `Superseded by <link>`. An undated,
unstatused document is not trustworthy.
