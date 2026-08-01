# Diagrams

## Diagrams live in the documents they explain

Mermaid, inline, in the Markdown that discusses them. They render on GitHub, they diff as text in
review, and they cannot drift into a stale PNG that nobody can regenerate because the person with
the source file left three years ago.

That last failure is the reason for the rule. Every architecture repository accumulates images
whose source is lost, and those images are then wrong forever because updating them is harder
than ignoring them.

## What lives in this directory

Only diagrams too large or too shared for a Markdown fence:

- **C4 model sources**, if a Structurizr workspace is adopted for the full model.
- **Diagrams referenced from several documents**, kept here so there is one copy to update.
- **Generated diagrams** — for example an entity relationship diagram produced from a schema —
  together with the script that generates them.

A diagram here is linked from the document that needs it, never duplicated into it.

## Conventions

**C4 levels.** Context (level 1) and container (level 2) live in
[system context](../docs/architecture/01-system-context.md). Component views (level 3) live in the
document for the service they describe. Code-level diagrams (level 4) are not maintained — the
code is the diagram, and a level 4 diagram is stale the week after it is drawn.

**Show failure paths.** A sequence diagram with only the happy path documents the easy half of
the behaviour and hides the half that causes incidents.

**Label the interesting arrows.** `-->` with no label makes the reader guess whether a call is
synchronous, whether it crosses a trust boundary, and what it carries. Where that matters, say so
on the arrow.

**Mark tenant boundaries.** In any diagram spanning tenants or spanning control plane and data
plane, the boundary is drawn explicitly. It is the platform's most important structural line and
a diagram that blurs it is misleading.

**One idea per diagram.** A diagram showing deployment, data flow and sequence at once shows none
of them clearly. Draw three.

## Generating

Any generated diagram carries a header comment naming the script that produced it and stating
that edits will be overwritten. A generated file that looks hand-editable will be hand-edited,
and the next regeneration will silently discard the change.
