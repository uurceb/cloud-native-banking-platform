# ADR-NNNN — Short imperative title

- **Status:** Proposed | Accepted | Superseded by `ADR-NNNN` (link it)
- **Date:** YYYY-MM-DD
- **Deciders:** roles or names
- **Related:** RFC, ADRs this supersedes or depends on

## Context

What situation forces a decision. Include the constraints that are real: regulatory obligations,
existing commitments, operational limits, team capability, cost. Someone reading this in five
years must be able to tell whether the situation still holds — because if it no longer does, the
decision may deserve revisiting.

State facts, not preferences. "We must retain audit records for seven years" is context. "We
prefer clean code" is not.

## Decision

What was decided, stated plainly and in the active voice. "We will …"

Be specific enough to be checkable. A decision nobody can tell whether they are complying with
is not a decision.

## Alternatives considered

For each realistic option, including the one chosen:

**Option — one-line summary**

What it is, what it would have given us, and why it was or was not chosen. An option dismissed
in a sentence was not seriously considered, and saying so honestly is better than inventing an
analysis.

## Consequences

**What this makes easier.**

**What this makes harder.** Required. Every architectural decision has costs; an ADR without
them is not trustworthy and will mislead whoever inherits it.

**What we must now do because of this.** New obligations: tests that must exist, operational
work that is now permanent, things that must be monitored.

## Revisit if

The specific conditions under which this decision should be reconsidered. This is what makes an
ADR useful over time rather than merely historical — it tells a future reader what to watch for.
