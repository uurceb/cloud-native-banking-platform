# 08 — API Design

Status: **Accepted** · Decision record: [ADR-0016](../adr/0016-api-idempotency-and-versioning.md)

The API is the platform's product surface. Banks, their integrators and embedded-finance hosts
build against it, and it will outlive several generations of the implementation behind it. It is
designed first, reviewed as a contract, and changed with the caution that implies.

## API first

The OpenAPI document is written and reviewed **before** the implementation. This is not
paperwork: the design review catches modelling errors while they are free to fix, and it lets
client work start in parallel.

The contract is then verified against the implementation in CI. A drift between the published
document and the running service fails the build — a specification that nobody enforces stops
being true within a release or two.

## Resource design

REST over HTTP, JSON, resource-oriented. Not because REST is fashionable, but because it is
universally understood by the integrators who consume it, and the platform's job is to be easy
to integrate with.

```
POST   /v1/payments                     initiate
GET    /v1/payments/{id}                retrieve
GET    /v1/payments?status=&cursor=     list
POST   /v1/payments/{id}/cancel         state transition as a sub-resource
GET    /v1/accounts/{id}/balance        derived resource
```

State transitions are sub-resources (`/cancel`), not `PATCH` operations with a magic status
field. The sub-resource form is self-documenting, individually authorisable, and each transition
gets its own validation rules and audit event.

**Naming:** plural nouns for collections, `camelCase` for JSON fields, ISO 8601 with an explicit
offset for timestamps, ISO 4217 for currency, ISO 3166 for country. Amounts always as an object,
never a bare number:

```json
{ "amount": { "minorUnits": 125000, "currency": "EUR" } }
```

`1250.00` as a JSON number invites a client to parse it into a float, and a float will
eventually lose a cent. Minor units as an integer makes that impossible. See
[ADR-0009](../adr/0009-money-representation.md).

## Idempotency

**Every mutating request carries an `Idempotency-Key` header.** Not optional on money-moving
endpoints — the request is rejected without one.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Service
    participant DB as Store

    C->>S: POST /v1/payments (Idempotency-Key: k1)
    S->>DB: claim k1 + request fingerprint
    alt first time
        DB-->>S: claimed
        S->>S: execute
        S->>DB: store response against k1
        S-->>C: 201 Created
    else replay, same fingerprint
        DB-->>S: exists, completed
        S-->>C: 201 Created (stored response, identical)
    else replay, in flight
        DB-->>S: exists, in progress
        S-->>C: 409 Conflict — retry shortly
    else same key, different payload
        DB-->>S: fingerprint mismatch
        S-->>C: 422 — key reused with different request
    end
```

The fingerprint check matters. Returning the stored response for a *different* request that
happened to reuse a key would silently discard a genuine payment. Detecting the reuse and
failing loudly is the only safe behaviour.

Keys are scoped per tenant and per endpoint, and retained at least 24 hours — long enough to
cover any realistic client retry, including a client that retries after an outage.

## Versioning

URL path versioning: `/v1/...`. It is unambiguous in a log line, unambiguous in a routing rule,
and immediately visible to an integrator reading a curl command. Header-based negotiation is
more elegant and more error-prone in practice.

**Additive changes do not bump the version.** New optional fields, new endpoints, new enum
values in responses. Clients must ignore fields they do not recognise; this expectation is
stated in the API documentation, because a client that breaks on an unknown field makes the API
unevolvable.

**Breaking changes ship a new version alongside the old.** Removing or renaming a field,
changing a type, adding a required request field, tightening validation, changing the meaning of
an existing value.

Deprecation is announced in the response — `Deprecation` and `Sunset` headers — with a support
window measured in quarters, never weeks. Banks cannot re-integrate on short notice, and an API
that breaks them will not be trusted again.

## Errors

RFC 9457 Problem Details, consistently, everywhere:

```json
{
  "type": "https://docs.platform.example/errors/insufficient-funds",
  "title": "Insufficient funds",
  "status": 422,
  "detail": "Available balance 45.00 EUR is below the requested 125.00 EUR.",
  "instance": "/v1/payments/018f4c1e-...",
  "correlationId": "018f4c1d-...",
  "errors": [
    { "field": "amount", "code": "insufficient_funds" }
  ]
}
```

The `correlationId` is always present. It is what turns a support conversation from "it failed
sometime yesterday" into a single trace lookup.

Status codes follow their actual meanings: `400` malformed, `401` unauthenticated, `403`
authenticated but not permitted, `404` absent or not visible to this caller, `409` state
conflict, `422` well-formed but semantically rejected, `429` rate limited with `Retry-After`.

**Error messages never leak internals.** No stack traces, no SQL, no internal hostnames, no
other tenant's data. The detail is useful to the caller and useless to an attacker.

## Pagination, filtering, sorting

**Cursor-based pagination.** Offset pagination skips and duplicates rows when the underlying
data changes between pages, which for a transaction list is not a cosmetic problem.

```json
{
  "data": [ ... ],
  "pagination": {
    "nextCursor": "eyJpZCI6IjAxOGY0YzFlIn0",
    "hasMore": true
  }
}
```

Cursors are opaque. Clients must not construct or parse them, which leaves us free to change the
underlying strategy.

Every collection endpoint has a default and a maximum page size. An endpoint that will return
everything if asked is a denial-of-service vector and an accidental full-table-scan waiting to
happen.

## Long-running operations

Payments are not instant. An API that pretends otherwise forces clients to hold connections open
through scheme processing.

`202 Accepted` with a resource to poll, plus a webhook for push notification. Clients choose
polling or webhooks; both are supported, because integrators' capabilities vary enormously.

Webhooks are signed (HMAC over the payload with a per-tenant secret), delivered with
at-least-once semantics and exponential backoff, and carry an event id so the receiver can
deduplicate. The signature verification helper ships in the SDK, because a webhook receiver that
does not verify signatures is an unauthenticated write endpoint.

## Consistency, stated honestly

Because contexts are eventually consistent, the API says so rather than pretending otherwise.

A payment that returns `201` has been accepted and recorded; it has not settled. The resource
carries its state, and the state machine is documented. Where a read is served from a projection
that may lag, the response carries `asOf`, so a client can tell the difference between "the
balance is 100" and "the balance was 100 as of 400 ms ago".

Hiding eventual consistency behind an API that implies immediacy pushes the problem onto every
integrator, who will each discover it separately in production.
