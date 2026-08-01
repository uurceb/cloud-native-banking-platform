# Runbook — <Service or Alert Name>

- **Owner:** team
- **Last reviewed:** YYYY-MM-DD
- **Last exercised:** YYYY-MM-DD

A runbook is written for someone woken at 03:00 who did not build this and may never have seen
it. Write for that reader. Assume no context, no access to the author, and impaired judgement
from being asleep four minutes ago.

Every alert links to a runbook. An alert without one wakes someone up to improvise, which is how
a contained incident becomes a large one.

> **A runbook that has never been exercised is a hypothesis.** Review dates are not enough —
> record when the procedure was last actually performed, in a drill or a real incident.

## What this covers

One or two sentences. Which alert or symptom brings someone here, and what this document will
and will not resolve.

## Severity and impact

What is broken from a customer's point of view — not from the system's. "Payments are failing for
tenant X" tells the responder what matters; "the outbox processor is lagging" does not, until it
is connected to a customer effect.

| Severity | Meaning here |
| --- | --- |
| SEV1 | Money movement stopped or incorrect; customer-visible outage |
| SEV2 | Degraded — elevated errors or latency, workaround available |
| SEV3 | No customer impact yet; will become one if unaddressed |

## First: is it contained?

Because tenants are isolated ([multi-tenancy](../architecture/04-multi-tenancy.md)), establish
scope before anything else — it changes the entire response.

- **One tenant?** Blast radius is one bank. Check that tenant's recent changes first: a plugin
  version, a configuration change, a cutover step.
- **Many tenants?** Suspect the platform: a release, a shared dependency, an infrastructure
  provider.

## Diagnosis

Ordered steps, most likely cause first. Each step states what to look at, what a healthy result
looks like, and what to do if it is not healthy.

```
1. <Check> — dashboard/query link
   Healthy: <what normal looks like>
   If not:  → go to Resolution A

2. <Check>
   Healthy: …
   If not:  → go to Resolution B
```

Include the actual queries and dashboard links. A responder should not have to construct a
PromQL query at 03:00.

Useful starting points for most incidents in this platform:

| Signal | What it tells you |
| --- | --- |
| `outbox_oldest_pending_age_seconds` rising | Events are not reaching consumers; downstream state is diverging now |
| `ledger_balance_check_failures_total` non-zero | **Critical.** A double-entry invariant did not hold. Escalate immediately. |
| `plugin_invocation_duration_seconds` elevated | A bank's own plugin, not the platform. Check plugin id and version. |
| `reconciliation_breaks_total` rising | Platform and legacy have diverged during migration |
| Error rate by tenant | Confirms whether it is one tenant or the fleet |

## Resolution

For each identified cause: the steps to fix it.

State clearly which steps are **safe to perform unilaterally** and which need a second person or
an escalation. Anything that touches money, the ledger, or a cutover routing rule needs a second
person — no exceptions, including at 03:00, and especially at 03:00.

```
Resolution A — <cause>
  1. <command or action>
  2. <verification: how you know it worked>
  Rollback: <how to undo step 1 if it makes things worse>
```

Every action that changes state has a stated way to verify it worked and a stated way to undo it.

## What not to do

The specific wrong moves for this system. This section prevents more damage than the resolution
section, because under pressure people reach for plausible actions that are wrong here.

Always true in this platform:

- **Never edit ledger postings or audit records.** There is no procedure that involves this. It
  is structurally prevented at the database level, and an attempt to work around that is itself
  an incident.
- **Never disable idempotency checks** to "clear a stuck queue". That is how duplicate payments
  are created.
- **Never apply a schema change to resolve an incident** without the normal migration process.
- **Never `kubectl apply` directly** — ArgoCD will revert it, and now the cluster and git
  disagree during an incident ([ADR-0015](../adr/0015-gitops-with-argocd.md)).

## Escalation

| When | Who | How |
| --- | --- | --- |
| Ledger imbalance, suspected data loss, suspected breach | Immediately, no triage first | … |
| Not resolved in 30 min | Next on call | … |
| Customer-visible >15 min | Incident commander + comms | … |
| Legal or regulatory implication | Compliance | … |

For a tenant-affecting incident, that tenant's contractual notification obligations may apply.
Check them; do not assume.

## After

- Restore any temporary mitigation to a permanent fix.
- Confirm the customer-facing symptom is actually resolved, not just the alert.
- If migration was involved, confirm reconciliation breaks have returned to their explained
  baseline.
- Blameless post-incident review within five working days.
- **Update this runbook.** If it was wrong, unclear, or missing a step, fix it now — while you
  remember what you actually needed and could not find.
