# ADR-0016 — Mandatory idempotency keys and URL path versioning

- **Status:** Accepted
- **Date:** 2026-08-01
- **Deciders:** Chief Software Architect
- **Related:** [API design](../architecture/08-api-design.md)

## Context

Two API properties matter more here than in most systems.

**Retries are inevitable and duplicates are financial.** Networks time out, clients retry,
proxies replay. A client that does not receive a response to `POST /payments` cannot know whether
the payment happened. Its only options are to retry — risking a duplicate payment — or not to
retry, risking a lost one. Neither is acceptable, and the API must remove the dilemma rather than
leaving it to each integrator.

**Consumers cannot be forced to upgrade.** Banks and their integrators run on release cycles
measured in quarters. An API change that breaks them will not be forgiven, and the platform's
API will be depended upon by many parties simultaneously running different client versions.

## Decision

**Every mutating request carries an `Idempotency-Key` header.** On money-moving endpoints it is
required, and a request without one is rejected.

The server records the key together with a **fingerprint of the request**. A replay with the same
key and the same fingerprint returns the stored response. A replay while the original is still in
flight returns `409`. **The same key with a different request body returns `422`** — it is never
treated as a replay, because returning a stored response for a genuinely different payment would
silently discard it.

Keys are scoped per tenant and per endpoint, retained at least 24 hours.

**Versioning is in the URL path:** `/v1/payments`. Additive changes — new optional fields, new
endpoints, new response enum values — do not bump the version, and clients are contractually
expected to ignore unrecognised fields. Breaking changes ship a new version running alongside the
old, with `Deprecation` and `Sunset` headers and a support window measured in quarters.

## Alternatives considered

### Idempotency

**Rely on client-generated resource identifiers** (client supplies the payment id, duplicate id
returns the existing resource). Elegant, no extra header. Rejected because it only covers
creation — it does nothing for state-transition endpoints like `/cancel` — and it forces
identifier generation onto every client, which many integrators handle poorly.

**Server-side deduplication on request content hash.** No client change needed. Rejected: two
genuinely distinct identical payments — the same amount to the same beneficiary twice, which is
entirely legitimate — would be incorrectly collapsed into one. The client must be the one to say
whether an operation is a retry.

**Idempotency optional.** Rejected on money-moving endpoints. Optional safety mechanisms are used
by the integrators who least need them and omitted by those who most do.

### Versioning

**Header-based content negotiation** (`Accept: application/vnd.platform.v2+json`). More RESTful,
keeps URLs stable. Rejected on practical grounds: it is invisible in a log line, invisible in a
routing rule, easy to omit, and awkward to demonstrate in a curl command or a browser. For an API
consumed by many integrators of widely varying sophistication, discoverability beats purity.

**Query parameter** (`?version=2`). Rejected — muddles a resource identifier with a protocol
concern, and interacts badly with caching.

**No versioning; never break.** Ideal and unachievable over twenty years.

**URL path — chosen.** Unambiguous everywhere it appears: logs, routes, documentation, support
conversations.

## Consequences

**Easier:** clients retry safely, which is the property that makes a payments API trustworthy;
duplicate payments from network failure become structurally impossible; the version in use is
visible in every log line and routing rule; multiple versions run concurrently so consumers
migrate on their own schedule.

**Harder:** idempotency key storage and its expiry are now infrastructure in every service that
mutates state. The fingerprint check adds a comparison to every mutating request. Running
multiple API versions concurrently means maintaining and testing more than one code path, and
old versions accumulate until they are actually retired — which requires the discipline to
enforce the sunset date rather than extending it indefinitely.

**Now required:** idempotency is a pipeline behaviour in the Application layer
([service blueprint](../architecture/03-service-blueprint.md)), positioned *outside* the
transaction so a replay short-circuits without opening one. It is in the service template, not
per-service work. Both SDKs generate and manage idempotency keys automatically, since an
integrator who has to remember is an integrator who will forget. Deprecation headers are emitted
from the moment a version is deprecated. A version is not removed before its announced sunset,
and the sunset is not extended by default.

## Revisit if

Nothing foreseeable. Both parts of this decision are the industry-standard approach for payment
APIs, and departing from what integrators already expect would itself be a cost.
