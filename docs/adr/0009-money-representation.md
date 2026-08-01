# ADR-0009 — Money as integer minor units with explicit currency

- **Status:** Accepted
- **Date:** 2026-08-01
- **Deciders:** Chief Software Architect
- **Related:** [data architecture](../architecture/07-data-architecture.md), [API design](../architecture/08-api-design.md)

## Context

How money is represented is one of the few decisions that, if wrong, produces defects that are
subtle, widespread, and discovered by customers rather than by tests.

Three failure classes are in scope:

**Binary floating point.** `0.1 + 0.2 != 0.3`. Errors accumulate across many operations. Over
millions of transactions this produces balances that are wrong by amounts small enough to escape
notice and large enough to fail an audit.

**Missing currency.** A bare number permits adding 100 EUR to 100 USD and getting 200 of
something. This is not a hypothetical bug; it is a routine one in systems that pass amounts as
scalars.

**Implicit rounding.** Every rounding point that is not explicit is a place where a cent can be
created or destroyed without anyone deciding it should be.

## Decision

Money is a **value object** carrying an integer amount in **minor units** and an explicit
**ISO 4217 currency**.

```csharp
public readonly record struct Money(long MinorUnits, Currency Currency);
```

- **Never** `float` or `double`, anywhere, in any layer. Enforced by an architecture test.
- Arithmetic between different currencies throws. There is no implicit conversion.
- Conversion is explicit, requires a rate, and records the rate used.
- Rounding is explicit at every point, with a stated rounding mode.
- Minor-unit scale comes from the currency: 2 for EUR and USD, 0 for JPY, 3 for BHD and KWD.
  Assuming 2 everywhere is wrong and produces real defects in real currencies.

Over the wire, always an object, never a bare number:

```json
{ "amount": { "minorUnits": 125000, "currency": "EUR" } }
```

In the database: `BIGINT` for minor units, `CHAR(3)` for currency, always adjacent, always
together.

## Alternatives considered

**`decimal` (.NET `System.Decimal`).** Base-10, 28–29 significant digits, no binary
representation error, and the conventional .NET answer. A close call, and rejected for four
reasons. It still permits inexact intermediate results in division. It is 16 bytes against 8,
which matters across billions of ledger postings. Its scale is implicit, so `1.5m` and `1.50m`
compare equal but serialise differently and can round-trip inconsistently through JSON and across
languages. And it does not carry a currency, so it must be wrapped in a value object anyway —
at which point minor units are the better payload.

`decimal` is used for *rates and factors* — interest rates, exchange rates — where fractional
precision is genuinely required and the value is not itself money.

**`double`.** Rejected without qualification.

**String-encoded decimals.** Exact and portable across languages. Rejected: arithmetic requires
parsing on every operation, comparison is error-prone, and database indexing and aggregation
suffer badly.

**Integer minor units — chosen.** Exact by construction, 8 bytes, unambiguous scale, portable
across every language and platform, and it makes the currency impossible to omit because the
value object requires it.

## Consequences

**Easier:** exact arithmetic with no accumulation error; currency mismatches fail at the point
of the mistake rather than silently; compact storage and fast comparison across huge posting
tables; unambiguous serialisation across languages, which matters for the SDK and for bank
integrators.

**Harder:** every display requires conversion to major units using the currency's scale, so a
formatting helper is mandatory rather than optional. Integrators accustomed to `1250.00` must
adapt — this is a documentation and SDK burden. Percentage and interest calculations need care:
compute in a higher-precision type, then round explicitly back to minor units at a defined point.

**Now required:** an architecture test failing the build on any `double` or `float` in a type
representing money. A `Money` value object in the shared kernel with arithmetic, comparison,
allocation and explicit rounding. A currency table carrying minor-unit scale per ISO 4217 —
never a hardcoded 2. Property-based tests: splitting an amount and re-summing returns the
original, exactly. Formatting helpers in both SDKs.

## Revisit if

Nothing foreseeable. This decision is stable across the platform's lifetime and any change would
be a rewrite of every financial code path.
