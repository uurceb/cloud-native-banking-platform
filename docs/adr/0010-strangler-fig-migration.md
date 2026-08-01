# ADR-0010 — Strangler fig migration; big bang is not offered

- **Status:** Accepted
- **Date:** 2026-08-01
- **Deciders:** Chief Software Architect, Delivery
- **Related:** [migration strategy](../architecture/11-migration-strategy.md)

## Context

The platform's purpose is to move banks off legacy core banking systems. The manner of that move
is the single largest determinant of whether a modernization programme succeeds.

Big-bang core replacement — build the new system, run a parallel period, cut over in one event —
has a consistent and well-documented failure pattern. The cutover window overruns. Rollback is
theoretically available but practically unthinkable, because by the time trouble is evident,
substantial customer data has been written to the new system and reversing means losing or
reconciling it under time pressure. The bank then operates degraded for weeks, under regulatory
scrutiny and press attention.

The root cause is structural, not executional: **risk is concentrated into a single irreversible
moment.** Better testing and more parallel-running reduce the probability but do not change the
shape of the risk.

## Decision

The platform supports **strangler fig migration only**. Big bang is not an option we build for,
document, or sell.

Modernization proceeds through phases, per capability and per customer segment: facade, read
shadow, write shadow, progressive cutover, decommission. Every phase is reversible, and the
reversal of the cutover phase is a routing change. Legacy remains authoritative until each
capability is proven under real traffic. Full detail in the
[migration strategy](../architecture/11-migration-strategy.md).

This is a **constraint on the architecture**, not a service offering. It requires that every
capability be independently routable, that the platform never assume it is authoritative, that
dual sources of truth be a supported operating mode, and that reconciliation be a first-class
component.

## Alternatives considered

**Big bang.** Shortest total programme duration on paper, single migration effort, no dual-run
overhead. Rejected: the risk is concentrated and irreversible, and the historical record of
these programmes is poor enough that offering it would be professionally indefensible.

**Parallel run then big-bang cutover.** The traditional compromise — run both systems for
months, compare, then switch everything at once. Better than pure big bang because differences
are found before cutover. Rejected because the *cutover itself* remains a single irreversible
event for the entire bank. Our phase 3 (write shadow) captures the comparison benefit, and phase
4 removes the concentrated risk by slicing the cutover.

**Greenfield migration** — new customers on the platform, existing on legacy, converge
eventually. Attractive for a bank launching a digital brand, and it is a legitimate deployment
shape we support. Rejected as the general answer: most banks cannot leave their existing book on
legacy indefinitely, and "converge eventually" tends to mean "run two cores forever", which is
worse than either alternative.

**Strangler fig — chosen.** Risk is distributed across many small reversible steps. Each
individual step is boring, which is the property that makes reverting one uneventful and
therefore actually likely to happen when it should.

## Consequences

**Easier:** each step is small and reversible; problems surface early on low-risk capabilities;
the bank sees value within months rather than years; rollback is routine rather than an incident;
the programme can pause without being stranded.

**Harder — and these costs are permanent for the duration:**

*Dual sources of truth during transition.* Dual-write, ongoing reconciliation, and the
operational discipline both require. This is the largest cost and it is not avoidable.

*Total programme duration is longer* than a big bang that goes well. It is far shorter than one
that does not.

*Every capability must be routable per segment*, which constrains the architecture — the gateway
becomes a critical control point and services cannot assume authority.

*The migration context must exist*, be built well, and then be deleted.

**Now required:** the edge gateway supports routing per capability and per segment
([ADR-0013](0013-yarp-edge-gateway.md)). A reconciliation engine with break classification, not
a script. Feature flags that can move a segment between platform and legacy without deployment.
An anti-corruption layer so legacy vocabulary never enters the domain model. Rehearsed rollback
at every phase. The ledger migrates last.

## Revisit if

Nothing. A bank insisting on big bang is a bank the platform is the wrong fit for, and saying so
plainly at the outset is better for both parties than accommodating it.
