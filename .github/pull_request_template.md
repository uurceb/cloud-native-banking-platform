## What and why

What changes, and what problem it solves. The diff shows what; use this space for why.

Link the RFC or ADR if this implements one. If this is an architectural change with neither, say
why not — see [CONTRIBUTING.md](../CONTRIBUTING.md).

## Type

- [ ] Feature
- [ ] Fix
- [ ] Refactor — no behaviour change
- [ ] Documentation
- [ ] Infrastructure / CI
- [ ] Architecture — **RFC and ADR required**

## Platform-first check

The rule that keeps this a platform rather than a collection of bank-specific behaviour. If this
change came from one bank's requirement, answer the first question honestly.

- [ ] No bank-specific logic in platform code.
- [ ] Anything a bank might reasonably want done differently is an extension point, configuration,
      a policy or a feature flag — not a platform behaviour.
- [ ] Works for a bank we have not met.

## Correctness

- [ ] No `float` or `double` anywhere near money.
- [ ] Every new consumer is idempotent, with a test that delivers the same message twice.
- [ ] Mutating endpoints require an `Idempotency-Key`.
- [ ] Ledger invariants unaffected, or changes are covered by tests.
- [ ] Tenant context is resolved on every new path.

## Data

- [ ] Migration included, with a rollback.
- [ ] Expand/contract used — this deploys safely during a rolling update, with old and new code
      running simultaneously.
- [ ] Retention considered for any new data.

## Tests

- [ ] Unit tests for domain invariants.
- [ ] Integration tests against real infrastructure — not mocks of our own datastores.
- [ ] Contract tests for anything published.
- [ ] Architecture tests pass.
- [ ] Security: authorisation enforced; cross-tenant access denied.

## Operations

- [ ] Metrics added, including a business metric where relevant.
- [ ] Alerts added, on symptoms rather than causes.
- [ ] Runbook written or updated for any new alert.
- [ ] Failure behaviour of new dependencies is deliberate and documented.

## Documentation

- [ ] Architecture documents updated where this changes them.
- [ ] Glossary updated if terms were added.
- [ ] ADR index updated if an ADR was added.
- [ ] Checked against the
      [feature documentation checklist](../docs/templates/feature-documentation-checklist.md).

## Migration impact

How does this behave for a bank mid-strangler, where legacy may still be authoritative for the
affected capability? "No impact" is a valid answer — state it explicitly rather than leaving it
blank.

## Risk and rollback

What could go wrong, and how this is reverted. If reverting is not a `git revert`, describe the
actual procedure.
