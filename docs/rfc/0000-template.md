# RFC-NNNN — Title

- **Status:** Draft | In Review | Accepted | Rejected | Implemented | Withdrawn
- **Author:** name
- **Created:** YYYY-MM-DD
- **Review closes:** YYYY-MM-DD (minimum five working days from opening review)
- **Produces ADR:** link, once accepted

## Summary

Two or three sentences. What is being proposed and why. A reader should be able to stop here and
know whether the rest concerns them.

## Motivation

What problem exists today. Be concrete: what breaks, what is slow, what a bank cannot do, what
an engineer keeps working around. Include evidence — an incident, a metric, a repeated request —
rather than an assertion that something is unsatisfactory.

State what happens if we do nothing. Sometimes that is the right answer, and an RFC that cannot
articulate the cost of inaction is usually premature.

## Proposal

The design, in enough detail to be argued with. Include:

- Diagrams — Mermaid, inline.
- The domain model, if it changes.
- API and event contracts, if any are added or changed.
- Data model and migration approach, if state is involved.
- How it behaves under failure.
- How it interacts with multi-tenancy, plugins, and the strangler migration. These three are
  where proposals most often turn out to be incompatible with the platform, and checking early
  is much cheaper than discovering it in implementation.

## Alternatives

What else was considered, and why it is not being proposed. Include the option of doing nothing.

An RFC with no alternatives section has usually not explored the problem, and reviewers should
say so.

## Impact

**Migration and compatibility** — what existing tenants, plugins or integrators must do. If the
answer is "nothing", say so explicitly; it is the most important sentence in the section.

**Security** — new trust boundaries, new data flows, new attack surface.

**Operations** — what must now be deployed, monitored, backed up, or responded to at 03:00.

**Performance** — expected effect on latency, throughput and cost.

**Documentation** — which architecture documents change.

## Open questions

What is genuinely undecided, and what would resolve it. List these honestly — an RFC presented as
complete when it is not wastes the reviewers' time and yours.

## Discussion

Substantive points raised in review and how they were addressed. Summarised here rather than left
in pull request comments, because comments are hard to find later and this is where a future
reader will look.

Record unresolved objections. They are the most useful part of the record if the decision turns
out to be wrong.
