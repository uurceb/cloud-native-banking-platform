# 11 — Migration Strategy

Status: **Accepted** · Decision record: [ADR-0010](../adr/0010-strangler-fig-migration.md)

This is the document that justifies the platform's existence. Everything else supports it.

## Big bang is not offered

A core banking replacement executed as a single cutover is the industry's most reliable way to
destroy a modernization programme. The failure mode is well documented and consistent: the
cutover weekend overruns, rollback is theoretically possible but practically unthinkable because
of the volume of data already written, and the bank operates in a degraded state for weeks under
regulatory and press attention.

The root cause is that risk is concentrated into one irreversible moment. So the platform is
designed to **distribute that risk across dozens of small, individually reversible steps**, each
one small enough that reverting it is uneventful.

This is a constraint on the architecture, not a service offering. There is no big-bang mode.

## Strangler fig

The platform grows around the legacy core, taking over one capability at a time. The legacy
system keeps running, and keeps being authoritative, until each capability has been proven.

```mermaid
graph TB
    subgraph P0["Phase 0 — Baseline"]
        C0[Channels] --> L0[(Legacy Core)]
    end
    subgraph P1["Phase 1 — Facade"]
        C1[Channels] --> G1[Edge Gateway]
        G1 --> L1[(Legacy Core)]
    end
    subgraph P2["Phase 2 — Read shadow"]
        C2[Channels] --> G2[Edge Gateway]
        G2 --> L2[(Legacy Core)]
        L2 -.->|CDC| PL2[Platform read models]
        G2 -.->|compare, discard| PL2
    end
    subgraph P3["Phase 3 — Write shadow"]
        C3[Channels] --> G3[Edge Gateway]
        G3 --> L3[(Legacy Core)]
        G3 -.->|shadow execute,<br/>compare, discard| PL3[Platform]
    end
    subgraph P4["Phase 4 — Progressive cutover"]
        C4[Channels] --> G4[Edge Gateway]
        G4 -->|"segment A (5%)"| PL4[Platform]
        G4 -->|"segment B (95%)"| L4[(Legacy Core)]
    end
    subgraph P5["Phase 5 — Decommission"]
        C5[Channels] --> G5[Edge Gateway]
        G5 --> PL5[Platform]
    end

    P0 --> P1 --> P2 --> P3 --> P4 --> P5
```

### Phase 0 — Discovery

Map the legacy system's capabilities to bounded contexts. Identify the data model, the
integration surface, the batch windows, the undocumented behaviours that everybody relies on.

The output is a capability inventory with a risk rating and a migration sequence. No code is
written in this phase, and skipping it is the most common cause of trouble in later ones.

### Phase 1 — Facade

Put the edge gateway in front of the legacy core. All traffic still reaches legacy; nothing has
changed functionally.

This phase is where the control point is established. Without it there is no way to route
traffic per capability and per segment later, and every subsequent phase depends on that
ability. It is low-risk, high-value, and it should be done early even if the rest of the
programme is still being argued about.

### Phase 2 — Read shadow

Change Data Capture — Debezium against the legacy database — streams changes into platform read
models, through the anti-corruption layer.

Reads are then served from legacy as before, but *also* computed from the platform and compared.
Differences are logged as reconciliation breaks. Customers see legacy output; the platform's
output is discarded.

This is where the data model translation is proven under real production data, including the
twenty years of edge cases nobody documented. It is uncomfortable and it is where the real
learning happens.

**Legacy is not modified.** CDC reads the database's transaction log. This matters — asking a
bank to change its mainframe to support the migration reintroduces exactly the risk we are
avoiding.

### Phase 3 — Write shadow

Write operations are executed against legacy as normal, and *also* executed against the platform
in shadow. The platform's result is compared and discarded.

Now the write path, the business rules and the ledger postings are proven against real traffic,
still at zero customer risk. Breaks are triaged: a genuine platform defect, a legacy behaviour
we did not know about, or an acceptable difference (timestamp precision, identifier format).

The exit criterion is a sustained break rate at zero for the capability, over a period long
enough to include month-end — because month-end processing is where legacy cores keep their most
surprising behaviour.

### Phase 4 — Progressive cutover

The platform becomes authoritative — for a slice.

Slicing is by **capability** and by **customer segment**, controlled by routing rules in the
gateway and feature flags. A realistic sequence for one capability:

```
internal test accounts  →  bank staff accounts  →  1% of retail  →  5%  →  25%  →  100%
```

At each step: watch the reconciliation breaks, watch the business metrics, wait long enough to
cover the relevant business cycle. Advance or revert.

**Reverting is a routing change.** Because it is cheap and unremarkable, it gets used when
things look slightly wrong — which is precisely the property that keeps small problems from
becoming incidents. A rollback that requires a decision meeting will not happen in time.

During this phase both systems hold data for the same capability. Dual-write keeps them
aligned, with **one explicitly authoritative side** at any moment. Reconciliation runs
continuously. This is the most operationally demanding phase, and the platform provides tooling
for it as a first-class feature rather than leaving it to spreadsheets.

### Phase 5 — Decommission

When a capability has run at 100% on the platform for long enough, legacy dual-write for it is
switched off, then the legacy capability is decommissioned.

Decommissioning is per capability, so the legacy core shrinks gradually rather than being
switched off in one act. Data is archived per retention requirements before anything is removed.

## Migration sequence

Order is chosen by risk, not by convenience. Start where being wrong is cheap.

| Order | Capability | Why here |
| --- | --- | --- |
| 1 | Notifications | No financial impact. Proves the pipeline end to end. |
| 2 | Customer / party read | High volume, no writes, immediately useful |
| 3 | Reporting and extracts | Read-only; validates data model against real reporting needs |
| 4 | Customer write and onboarding | First writes, contained blast radius |
| 5 | Workflow and approvals | Orthogonal to money movement |
| 6 | Accounts, read then write | Approaching the core |
| 7 | Internal transfers | First money movement, entirely within the bank |
| 8 | Outbound payments | External schemes, irreversible once sent |
| 9 | Cards | Latency-critical, complex settlement |
| 10 | Lending | Long-lived contracts, complex state |
| 11 | **Ledger** | **Last.** Highest risk, and everything else depends on it. |

The ledger moves last for the same reason it is a separate context: it is the one place where
being wrong is unrecoverable, and by the time it moves, every other capability has already been
proven against it.

## Anti-corruption layer

Legacy vocabulary does not enter the platform. The migration context translates, in both
directions, and it is the only context permitted to know what a legacy field is called.

```mermaid
graph LR
    subgraph LEG["Legacy"]
        MF[Mainframe · COBOL copybooks]
        FF[Batch flat files]
        ISO[ISO 8583]
        DB[(Legacy DB)]
    end
    subgraph ACL["Anti-Corruption Layer"]
        AD1[Mainframe Adapter]
        AD2[File Adapter]
        AD3[Scheme Adapter]
        AD4[CDC Pipeline]
        TR[Translation & mapping]
    end
    subgraph PLAT["Platform Domain"]
        DOM[Clean domain model]
    end

    MF --> AD1 --> TR
    FF --> AD2 --> TR
    ISO --> AD3 --> TR
    DB --> AD4 --> TR
    TR --> DOM
```

Without this discipline, EBCDIC field names, packed decimals, 6-character account keys and
copybook redefinitions propagate into the domain model — and then the platform has inherited the
legacy system's constraints permanently, which defeats the entire exercise.

The migration context is designed to be **deleted** when the programme completes. Its adapters
are not "integration code we will keep"; they are scaffolding with a scheduled end.

## Reconciliation

A first-class component, not a script someone maintains.

```mermaid
graph LR
    L[(Legacy state)] --> R[Reconciliation Engine]
    P[(Platform state)] --> R
    R --> M{Match?}
    M -->|yes| OK[Recorded, no action]
    M -->|no| BR[Break record]
    BR --> CL[Classify:<br/>timing · mapping · defect · legacy quirk]
    CL --> DASH[Break dashboard + alert]
    DASH --> ACT[Triage and resolve]
```

It runs continuously through phases 2 to 4 and produces a break report with classification, so
that "12 breaks today" becomes "11 timing differences that will clear at settlement and 1
genuine defect".

**Break rate is the primary cutover gate.** No capability advances a segment while unexplained
breaks exist. Not "few breaks" — *explained* breaks. An unexplained difference between two
systems that both claim to know a customer's balance is exactly the thing that must never reach
production.

## Rollback

Every phase is reversible, and the reversal is rehearsed rather than theoretical.

| Phase | Rollback |
| --- | --- |
| 1 Facade | Remove the gateway route; traffic returns to legacy directly |
| 2 Read shadow | Stop comparison. No customer impact — it was never in the path. |
| 3 Write shadow | Stop shadow execution. No customer impact. |
| 4 Cutover | Routing change back to legacy; dual-write kept the legacy side current |
| 5 Decommission | The one irreversible step, taken only after a long, stable period at 100% |

Phase 4 rollback works *only because* dual-write kept legacy current. That is why dual-write is
maintained throughout cutover even though it is operational overhead — it is the insurance
premium that makes the reversibility real.

## What makes this succeed

Honest observations, worth stating because programmes fail on these rather than on technology:

**Reconciliation is the whole game.** A programme that cannot prove the two systems agree cannot
safely cut over, regardless of how good the new system is.

**Rollback must be boring.** If reverting requires an incident bridge, it will be delayed past
the point where it helps.

**Slice by capability *and* segment.** Capability alone is still too big a step for a large bank.

**The ledger goes last.** Every instinct to "start with the core because everything depends on
it" is wrong. Start where a mistake costs nothing.

**Legacy stays authoritative longer than anyone is comfortable with.** The discomfort is the
point; it is what keeps the risk contained.
