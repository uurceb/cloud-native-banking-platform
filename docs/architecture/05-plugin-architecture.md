# 05 — Plugin Architecture

Status: **Accepted** · Decision record: [ADR-0006](../adr/0006-plugin-execution-model.md)

The plugin system is what makes "platform first, bank second" enforceable rather than
aspirational. If a bank cannot get its requirement met through a plugin, the pressure to fork
becomes irresistible — and the moment one fork exists, the platform is finished. So the plugin
system's job is to make forking unnecessary.

## Extension points

An extension point is a published, versioned interface at a place where the platform anticipated
that banks would differ. The platform owns it. It is generic across all banks.

| Extension point | Fires when | May |
| --- | --- | --- |
| `ITransferValidator` | Before a transfer is authorised | Allow, deny with reason, or require approval |
| `IWorkflowStep` | During a workflow execution | Execute custom logic in a step |
| `INotificationChannel` | Notification dispatch | Deliver through a bank-specific channel |
| `IIntegrationAdapter` | Outbound integration | Call bank-specific external systems |
| `IAuthorizationPolicy` | Authorisation decision | Further restrict access — never widen |
| `IAmlScreener` | Payment and onboarding screening | Screen against bank-chosen AML provider |
| `IFraudEvaluator` | Payment risk evaluation | Score and advise allow/challenge/deny |
| `IReportGenerator` | Report generation | Produce bank/regulator-specific formats |
| `IFeeCalculator` | Fee assessment | Compute fees under bank-specific rules |
| `ILimitPolicy` | Limit evaluation | Apply bank-specific limit structures |

The list grows. Adding an extension point is an architectural change requiring an ADR, because
each one is a permanent public contract — easy to add, effectively impossible to remove once
banks depend on it.

### Designing one

An extension point must be:

- **Generic.** If it is meaningful only to the bank that asked for it, it is the wrong
  abstraction. Design for the class of need, not the instance.
- **Narrow.** It receives exactly the data required for its decision and no more. A plugin
  handed the whole `Payment` aggregate gets coupled to the internal model and constrains platform
  refactoring forever.
- **Pure where possible.** A plugin that decides is easier to reason about, test, time-bound and
  fail safely than one that acts. Prefer returning a decision to performing an effect.
- **Versioned.** Semantic versioning. A breaking change ships as `V2` alongside `V1`, with an
  announced deprecation window measured in quarters.
- **Failure-defined.** Every extension point declares what happens on plugin timeout, exception
  or unavailability. There is no default, because the correct answer differs: a fraud evaluator
  that is down should probably fail *closed*; a notification channel that is down should
  certainly fail *open*.

## Execution model

Plugins are bank-authored code. The platform must survive a plugin that is slow, that leaks
memory, that throws, that never returns, or that is actively hostile. The model is therefore
tiered by trust:

```mermaid
graph TB
    SVC[Banking Service]

    subgraph T1["Tier 1 — In-process, AssemblyLoadContext"]
        ALC[Collectible ALC<br/>first-party & vetted plugins only]
    end
    subgraph T2["Tier 2 — Out-of-process, gRPC"]
        PH[Plugin Host pod<br/>third-party & untrusted<br/>CPU/memory limits, own lifecycle]
    end
    subgraph T3["Tier 3 — Declarative policy"]
        OPA[OPA / Rego<br/>no arbitrary code at all]
    end

    SVC -->|lowest latency<br/>weakest isolation| ALC
    SVC -->|default for bank code<br/>strong isolation| PH
    SVC -->|policy decisions| OPA

    SVC --> CB{Timeout ·<br/>circuit breaker ·<br/>failure policy}
```

**Tier 3 first.** If the requirement is a decision over data, express it as policy. No arbitrary
code, no isolation problem, and it is inspectable, testable and auditable. Most authorisation and
limit customisation lands here.

**Tier 2 is the default for bank-authored code.** Out-of-process costs a few milliseconds of gRPC
and buys real isolation: OS-level memory and CPU limits, independent crash and restart, no shared
heap. A plugin that hangs consumes a plugin-host worker, not a payment-service thread.

**Tier 1 is the exception.** Collectible `AssemblyLoadContext` for first-party plugins and
third-party plugins that have passed review, where latency genuinely does not permit a network
hop — card authorisation being the real case. `AssemblyLoadContext` is an *isolation* mechanism,
not a *security* mechanism: it does not stop `Environment.Exit`, unbounded allocation, or
reflection into the host. Tier 1 is a trust decision, not a technical safeguard, and is recorded
as such.

### Guardrails, always

Regardless of tier, every invocation is wrapped:

| Guardrail | Default |
| --- | --- |
| Timeout | 200 ms for synchronous decision points, configurable per point |
| Circuit breaker | Opens after a failure threshold; applies the declared failure policy while open |
| Concurrency limit | Bounded per plugin, so one cannot exhaust the host |
| Resource quota | CPU and memory limits on the plugin host pod (tier 2) |
| Retry | Only for idempotent extension points; never for ones with side effects |
| Telemetry | Every invocation traced and timed, attributed to plugin id and version |

A plugin's latency appears on the bank's own dashboards. Making the cost of a slow plugin
visible to the bank that wrote it is the most effective control available.

## Distribution and trust

```mermaid
sequenceDiagram
    participant D as Bank Developer
    participant CI as Bank CI
    participant REG as Plugin Registry
    participant TE as Tenant Engine
    participant PH as Plugin Host (cell)

    D->>CI: push plugin source
    CI->>CI: build, test against SDK contract tests
    CI->>REG: publish signed artefact + SBOM
    REG->>REG: verify signature, scan, check SDK compatibility
    TE->>REG: bank approves version for environment
    TE->>PH: desired state via GitOps
    PH->>REG: pull artefact, verify digest & signature
    PH->>PH: load into isolated context
    Note over PH: version pinned per tenant per environment;<br/>rollback is a git revert
```

Plugins are signed, digest-pinned, scanned, and accompanied by an SBOM. A plugin is promoted
through the bank's own environments exactly like platform code: dev, test, production, with the
same GitOps mechanism and the same rollback.

Contract tests ship *with the SDK*. A bank runs them in its own CI, and they are the gate for
publication. That way an incompatible plugin fails in the bank's pipeline rather than in the
bank's production cell.

## The SDK

Two packages, deliberately separate:

**`Platform.Plugin.Abstractions`** — extension point interfaces, the context objects passed to
them, and the result types. Semantically versioned, no dependencies beyond the base class
library, and stable to the point of being boring. It contains no implementation.

**`Platform.Developer.Sdk`** — the client for consuming platform APIs: typed clients, auth
handling, retry and idempotency helpers, pagination, webhook verification. Used for
integrations and embedded finance, not for plugin authoring.

Keeping them separate means a bank writing a plugin does not take a dependency on an HTTP client
stack, and a bank consuming APIs does not take a dependency on plugin contracts.

## Worked example

A bank requires that transfers above €10,000 to a first-time beneficiary are held for review
between 22:00 and 06:00.

Nothing about that requirement belongs in platform code. It is a plugin:

```csharp
public sealed class NightTimeLargeTransferValidator : ITransferValidator
{
    private readonly ITransferValidatorContext _context;

    public ValueTask<ValidationResult> ValidateAsync(
        TransferValidationRequest request,
        CancellationToken cancellationToken)
    {
        var localTime = _context.TenantLocalTime;
        var isNight = localTime.Hour >= 22 || localTime.Hour < 6;

        if (isNight
            && request.Amount > Money.Of(10_000, Currency.Eur)
            && request.Beneficiary.IsFirstTime)
        {
            return ValueTask.FromResult(
                ValidationResult.RequiresApproval("night-time-large-new-beneficiary"));
        }

        return ValueTask.FromResult(ValidationResult.Allow());
    }
}
```

Note what the plugin does *not* receive: the account, the ledger, the customer record, or any
ability to move money. It receives the amount, the beneficiary's first-time status and the
tenant's local time — exactly enough to decide — and it returns a decision the platform then
enforces. That narrowness is the design, not an oversight.
