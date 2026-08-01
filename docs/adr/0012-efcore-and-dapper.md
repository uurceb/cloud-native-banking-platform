# ADR-0012 — EF Core for writes, Dapper for reads

- **Status:** Accepted
- **Date:** 2026-08-01
- **Deciders:** Chief Software Architect
- **Related:** [data architecture](../architecture/07-data-architecture.md), [ADR-0004](0004-hexagonal-clean-architecture.md)

## Context

The write path and the read path have genuinely different needs, and a single data access
strategy serves one of them badly.

**Writes** load an aggregate, execute domain behaviour, and persist the result. They need
object-relational mapping rich enough to express value objects and encapsulated collections
without leaking persistence concerns into the domain, plus change tracking, unit of work and
optimistic concurrency.

**Reads** need to answer a query, often across several tables, and return a flat projection.
They do not need aggregates, change tracking, or identity mapping — all of which cost time and
memory for no benefit. They need predictable SQL and predictable performance.

## Decision

**EF Core for the write path.** Aggregates are mapped with owned types for value objects and
backing fields for encapsulated collections, so the domain model does not have to compromise its
shape for persistence.

**Dapper for the read path.** Hand-written SQL returning flat read DTOs.

This is CQRS at the persistence level within one database — two access strategies, not two data
stores. Separate read stores are adopted only where a specific need justifies one (reporting
projections, card authorisation caches), each with its own justification, never as a default.

Both sit behind ports declared in the Application layer, so the choice stays an infrastructure
detail ([ADR-0004](0004-hexagonal-clean-architecture.md)).

## Alternatives considered

**EF Core for everything.** One technology, one mental model, LINQ throughout. Rejected for
reads: complex reporting queries generate SQL that is hard to predict and sometimes pathological,
and diagnosing a slow query means reading generated SQL and working backwards to the LINQ that
produced it. Tracking overhead on large read sets is pure waste. Most importantly, the queries
that matter most for performance are exactly the ones where we most want to control the SQL
directly.

**Dapper for everything.** Full SQL control, minimal overhead, no mapping surprises. Rejected for
writes: without change tracking and unit of work, every aggregate save becomes hand-written
insert/update/delete logic that must correctly handle child collections and concurrency. That is
a large volume of error-prone code, and errors in it corrupt data.

**A different ORM** (NHibernate, Linq2Db). Rejected: no advantage sufficient to offset EF Core's
position as the default in the .NET ecosystem, which matters over twenty years for hiring,
documentation and library support.

**Raw ADO.NET.** Maximum control, maximum boilerplate. Rejected — Dapper provides the same
control with the mapping tedium removed.

**EF Core + Dapper — chosen.** Each tool used for the job it is genuinely good at, at the cost of
two technologies in the codebase.

## Consequences

**Easier:** rich domain models persist without distortion; read queries are explicit, tunable and
inspectable; performance-critical reads can be optimised without touching the write model; slow
queries are diagnosed by reading the SQL that was actually written.

**Harder:** two data access technologies to know, and a decision to make about which applies —
mitigated by a clear rule (commands use EF Core, queries use Dapper) rather than case-by-case
judgement. Hand-written SQL is not refactored automatically when the schema changes, so schema
changes require finding affected queries. Dapper queries need integration tests against a real
schema to catch that class of breakage, which is required anyway under the
[testing strategy](../architecture/13-testing-strategy.md).

**Now required:** the rule is enforced by convention and review — commands never use Dapper,
queries never use `DbContext`. Every Dapper query has an integration test against a real
PostgreSQL schema via Testcontainers, so a schema change that breaks a query fails the build
rather than production. EF Core migrations remain the single source of schema truth; Dapper
queries follow the schema, never define it.

## Revisit if

Read query complexity grows to where a materialised projection store outperforms querying the
transactional database. That is a per-case decision about a specific read model, not a reversal
of this one.
