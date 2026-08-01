# ADR-0004 — Hexagonal and Clean Architecture in every service

- **Status:** Accepted
- **Date:** 2026-08-01
- **Deciders:** Chief Software Architect
- **Related:** [service blueprint](../architecture/03-service-blueprint.md)

## Context

Over a twenty-year life, everything peripheral to a service changes: the ORM, the message
broker, the HTTP framework, the serialisation format, the cloud provider, the database version.
What does not change nearly as fast is what a debit is, what an unbalanced journal entry means,
or what makes a payment eligible for straight-through processing.

If business rules are entangled with infrastructure, each of those peripheral changes becomes a
rewrite of the rules, and each rewrite is an opportunity to get a financial rule subtly wrong.

## Decision

Every service uses the same internal layering — Domain, Application, Infrastructure, Host — with
dependencies pointing inward only. Infrastructure implements ports declared in Application.
Domain depends on nothing.

The full structure is in the [service blueprint](../architecture/03-service-blueprint.md).

**Layering is enforced by architecture tests that fail the build**, not by review.

## Alternatives considered

**Traditional layered architecture** (UI → Business → Data). The default in enterprise .NET.
Rejected because the business layer depends on the data layer, which means business rules are
written against the persistence model. Change the persistence model and the rules change with
it. This is precisely the coupling we are avoiding.

**Transaction script / anaemic model with services.** Simple, familiar, fine for CRUD. Rejected
for the core banking contexts, where invariants are rich: an anaemic model puts those invariants
in service classes, from where they get duplicated, and a duplicated financial invariant is one
that will eventually be enforced in one place and not another.

**Vertical slice architecture.** Genuinely appealing — feature-per-folder, minimal indirection,
and it avoids speculative abstraction. Rejected as the primary structure because it gives no
protection against infrastructure leaking into rules, and its strength (each slice independent)
is a weakness when many slices must enforce the same financial invariant. We adopt its good
habit — organising by domain concept rather than technical role — *within* the layers.

**Hexagonal + Clean — chosen.** Domain isolation is the property that matters most here, and it
is the one property these give unambiguously.

## Consequences

**Easier:** domain logic is testable with no infrastructure; infrastructure is replaceable;
uniformity means an engineer who knows one service knows all of them; the model can be read
without wading through persistence concerns.

**Harder:** more projects and more mapping. A DTO at the edge, a domain model inside, and a
persistence mapping between them is three representations of one concept, and engineers new to
the pattern experience that as ceremony. There is a real risk of over-abstraction — ports
invented for things that will never have a second implementation.

**Now required:** architecture tests in every service, failing the build. A service template so
the correct structure is the default rather than an effort. Review vigilance against speculative
ports: an abstraction earns its place with a second implementation or a genuine boundary, not
with a hypothetical.

We explicitly permit **pragmatism in generic contexts.** Notification templates and reference
data are CRUD. Forcing aggregates and domain services onto them is ceremony with no benefit.
The full pattern is mandatory in Ledger, Payments, Accounts, Cards and Lending — where the
invariants live — and applied with judgement elsewhere.

## Revisit if

Architecture tests are being routinely suppressed rather than obeyed — that means the rules are
wrong or the boundaries are wrong, and either way the situation needs examining rather than
tolerating.
