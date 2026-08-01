# /samples — Reference Implementations

Working examples that a bank's developers copy from. Their purpose is to make the correct
approach the obvious one — a good sample prevents more bad architecture than a good document,
because developers read samples first and read documentation when the sample does not work.

```
/samples
├── plugins/          One per extension point
├── integrations/     Consuming the platform API via the developer SDK
└── migration/        Legacy adapter and reconciliation examples
```

## What a sample must be

**Complete and runnable.** A sample that does not build teaches nothing and destroys trust in
every other sample.

**Correct, not merely illustrative.** Samples are copied into production. A sample that skips
error handling, ignores cancellation, or omits idempotency ships those omissions into banks'
production systems. There is no such thing as a sample that is "just for demonstration" — it will
be pasted.

**Tested in CI, using the SDK's own contract tests.** When the SDK changes, the samples break in
our pipeline rather than in a bank's.

**Small.** One concept per sample. A sample demonstrating fraud evaluation, custom notification
routing and a workflow step at once demonstrates none of them clearly.

## What samples must never contain

**A real bank's rules, data, or name.** Samples are public. Use plausible fictional banks and
obviously synthetic data.

**Anything resembling a credential**, including a fake one that looks real enough to be copied
into a configuration file and committed.

**A workaround for a platform limitation.** If a sample needs a hack to accomplish something
reasonable, that is a defect report against the platform, not a sample. Shipping the workaround
teaches every bank to depend on it, and then it can never be fixed.

## Status

Empty. Samples arrive alongside the extension points they demonstrate — an extension point
without a sample is not finished.
