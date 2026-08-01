# ADR-0001 — Record architecture decisions

- **Status:** Accepted
- **Date:** 2026-08-01
- **Deciders:** Chief Software Architect

## Context

This platform is expected to be maintained for twenty years or more. Core banking systems are
replaced rarely; the one being built here will outlast the tenure of everyone who starts it.

Over that horizon the dominant failure mode for an architecture is not a bad decision — it is a
*forgotten* decision. Someone encounters a constraint that looks arbitrary, sees no reason for
it, removes it, and discovers the reason in production. Or the reverse: a constraint that made
sense under conditions that no longer hold is preserved indefinitely because nobody knows whether
it is still needed, and the architecture accretes rules nobody can justify.

Both failures come from the same root: the reasoning was not written down at the moment it was
alive.

## Decision

We will record every significant architectural decision as an ADR in `/docs/adr`, numbered
sequentially, using the [template](0000-template.md).

An accepted ADR is immutable. When a decision changes, a new ADR supersedes it and the original
is updated only to record that supersession. The obsolete reasoning stays readable, because
understanding why we once believed something is often the fastest route to understanding whether
the new belief is right.

Every ADR must record the alternatives considered and the negative consequences accepted.

## Alternatives considered

**Nothing — rely on code and commit history.** Code shows what, never why. Commit messages are
too granular and are not discoverable by someone asking a structural question. Rejected.

**A wiki.** Editable by anyone, no review, no version history tied to the code, and it drifts
until nobody trusts it. Rejected — decisions must be reviewed like code and live with it.

**Design documents only.** Design documents describe a system at a moment. They are long, they
go stale as a whole, and they do not isolate individual decisions or record when one was
reversed. We keep design documents *and* ADRs, for different jobs.

**ADRs — chosen.** Small, immutable, reviewed through pull request, versioned with the code,
individually addressable. Cheap enough that they actually get written, which is the property
that matters most.

## Consequences

**Easier:** onboarding; evaluating proposed changes against original intent; regulatory and
audit conversations about why controls exist; avoiding relitigation of settled questions.

**Harder:** every significant change now costs an extra hour of writing, and there is a
continuing discipline cost in keeping ADRs from becoming stale advocacy documents.

**Now required:** ADRs are part of the definition of done for architectural change, reviewed in
the same pull request as the code they govern. The index in [README](README.md) is kept current.

## Revisit if

Never, realistically. If ADRs are not being written, that is a discipline problem to fix rather
than a decision to reverse.
