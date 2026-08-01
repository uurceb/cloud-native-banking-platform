# 13 — Testing Strategy

Status: **Accepted**

In a banking platform, tests are how we demonstrate that money is handled correctly. That framing
changes what is worth testing: the goal is not coverage percentage, it is confidence that
financial invariants hold under every condition we can construct.

## Layers

```mermaid
graph TB
    CHAOS[Chaos — resilience under failure]
    SEC[Security — authz, isolation, injection]
    PERF[Performance — latency, throughput, soak]
    E2E[End to end — critical journeys only]
    CONTRACT[Contract — published APIs and events]
    ARCH[Architecture — layering rules]
    INT[Integration — real infrastructure]
    UNIT[Unit — domain logic]

    UNIT --> INT --> ARCH --> CONTRACT --> E2E --> PERF --> SEC --> CHAOS
```

### Unit tests — domain logic

The domain layer has no dependencies, so its tests are fast and deterministic and there is no
excuse for gaps.

What matters is testing **invariants and behaviour**, not getters:

```csharp
[Fact]
public void JournalEntry_cannot_be_created_unbalanced()
{
    var postings = new[]
    {
        Posting.Debit(cashAccount, Money.Of(100_00, Currency.Eur)),
        Posting.Credit(revenueAccount, Money.Of(99_00, Currency.Eur))
    };

    var act = () => JournalEntry.Create(reference, valueDate, postings);

    act.Should().Throw<UnbalancedJournalEntryException>();
}
```

**Property-based testing for financial arithmetic.** Money, rounding, currency conversion and
interest calculation are exactly the places where hand-picked examples miss the case that
matters. Properties like *no sequence of postings ever leaves an account's total debits and
credits unequal* or *splitting an amount and re-summing it returns the original* catch a class of
defect that example-based tests do not.

### Integration tests — real infrastructure

Against real PostgreSQL, real RabbitMQ, real Redis, via Testcontainers. Never against mocks of
infrastructure.

A mocked repository verifies that the code called the method we expected. It says nothing about
whether the SQL is valid, the transaction isolation is right, the constraint fires, or the
concurrent update is detected — and those are the failures that reach production.

Required coverage:
- Every repository against a real schema.
- Every migration applied forward and rolled back.
- **The outbox: crash between state change and publication leaves a recoverable state.**
- **Every consumer: delivering the same message twice produces one effect.** Idempotency is
  asserted, never assumed. See [event-driven architecture](06-event-driven-architecture.md).
- Concurrency: simultaneous updates to one aggregate resolve correctly.

### Architecture tests — rules that fail the build

Layering is enforced by test, not by review, because review discipline decays and a failing build
does not.

```csharp
[Fact]
public void Domain_depends_on_nothing()
{
    var result = Types.InAssembly(DomainAssembly)
        .Should().NotHaveDependencyOnAny(
            "Microsoft.EntityFrameworkCore",
            "Microsoft.AspNetCore",
            "System.Net.Http",
            "RabbitMQ.Client")
        .GetResult();

    result.IsSuccessful.Should().BeTrue();
}
```

Rules enforced: domain depends on nothing; application depends only on domain; infrastructure
never referenced by application except through ports; no service references another service's
persistence assembly; no `DateTime.Now` or `DateTime.UtcNow` anywhere (time is injected); no
`double` or `float` in any type representing money; every public API DTO lives in a `Contracts`
assembly.

These catch the slow erosion that turns a clean architecture into a ball of mud over years — one
reasonable-looking shortcut at a time.

### Contract tests — published surfaces

Anything another party depends on is verified against its published contract: HTTP APIs against
the OpenAPI document, integration events against their schemas, and **plugin extension points
against the SDK**.

Plugin contract tests **ship with the SDK** so a bank runs them in its own CI. That way an
incompatible plugin fails in the bank's pipeline rather than in the bank's production cell.
See [plugin architecture](05-plugin-architecture.md).

Consumer-driven: a consumer publishes what it depends on, and the provider's build fails if a
change would break it. This is how a platform with many independent consumers evolves without
either freezing or breaking them.

### End-to-end tests — few, and only the critical journeys

Slow, brittle, and expensive to maintain. Kept to the journeys where a failure is unacceptable:

- Customer onboarding through to first account.
- Internal transfer, end to end, with correct ledger postings.
- Outbound payment through a simulated scheme, including settlement.
- Card authorisation, clearing and settlement.
- A payment requiring approval, through the workflow.
- **A strangler cutover: route a capability to the platform and back.**

A large end-to-end suite becomes a source of false failures that people learn to re-run until
green, at which point it provides negative value.

### Performance tests

Against the SLOs in [observability](10-observability.md), not against arbitrary numbers.

Load at expected peak, stress to find the breaking point, soak for 24 hours to catch leaks and
connection exhaustion, and spike to verify autoscaling responds. Card authorisation gets
particular attention because it has the tightest latency budget in the platform.

Run per release for services on the critical path. A performance regression discovered in
production is a regression that has already affected customers.

### Security tests

Automated in CI: SAST, dependency scanning, secret scanning, container scanning, IaC scanning.
A critical finding fails the build.

Specific to this platform, and tested explicitly:
- **Cross-tenant isolation:** a request authenticated for tenant A cannot reach tenant B's data,
  asserted directly rather than assumed from the deployment topology.
- **Authorisation:** every endpoint rejects an unauthorised caller. Missing authorisation is
  tested for by enumerating endpoints, so a new endpoint without a policy fails.
- **Plugin sandbox:** a plugin cannot exceed its quota, escape its timeout, or reach the network
  outside its allowlist.
- **Audit immutability:** attempts to update or delete audit records fail at the database level.

Penetration testing per release cycle, by an external party, as banking clients require.

### Chaos tests

Run in a dedicated environment on a schedule, verifying that declared degradation is what
actually happens:

| Injected failure | Expected behaviour |
| --- | --- |
| Database primary lost | Failover; requests error briefly, then recover; no data loss |
| Broker unavailable | Outbox accumulates; nothing lost; drains on recovery |
| Plugin host unavailable | Declared failure policy applies per extension point |
| A plugin hangs | Timeout, circuit opens, service unaffected |
| Network partition | Circuit breakers open; no cascading failure |
| Node lost | Rescheduled; PDB respected; no outage |
| Legacy core unavailable (migration) | Platform continues per routing rules; breaks flagged |

The purpose is to find out whether the resilience we documented is real. Every one of these
behaviours is claimed somewhere in this architecture; chaos testing is how the claims are kept
honest.

## What is required, when

| Change | Required |
| --- | --- |
| Domain logic | Unit + architecture |
| New use case | Unit + integration + contract if published |
| New endpoint | Contract + integration + security (authz) |
| New event or consumer | Integration incl. **duplicate delivery** + contract |
| Schema change | Migration up and down + integration |
| New extension point | Contract + SDK tests + plugin isolation |
| Cutover-affecting change | End-to-end cutover + rollback |
| Anything on the payment path | All of the above + performance |

## What we do not do

**No chasing a coverage number.** A team optimising for a percentage writes tests for trivial
code and leaves the hard paths untested. We require coverage of financial invariants, error
paths and boundaries; the percentage that results is an observation, not a target.

**No mocking what we own.** Mock external systems at their boundary — scheme, bureau, provider.
Never mock our own repositories, our own database, or our own broker.

**No tests that depend on execution order or shared mutable state.** They pass locally and fail
in CI, and the response is usually to re-run rather than to fix.
