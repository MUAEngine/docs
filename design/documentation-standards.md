<!--
  SPDX-License-Identifier: MIT
  Copyright (c) 2026 Maifee Ul Asad
-->

# Documentation standards

| Field | Value |
|-------|-------|
| Author | Maifee Ul Asad |
| Status | Accepted |
| Date | 2026-12-27 |
| License | MIT |

Goal G6 says everything is documented. Risk R7 says documentation that drifts
is worse than none, because it misleads with authority. These standards exist
to serve the first while defending against the second.

---

## The rule that matters most

**Documentation lands in the same commit as the code it describes.** Not the
next commit, not the next release. A change that alters behaviour and does not
alter its documentation is incomplete, and is sent back in review.

Everything else below is detail.

---

## Document structure

Every Markdown document in `docs` opens with:

```markdown
<!--
  SPDX-License-Identifier: MIT
  Copyright (c) 2026 Maifee Ul Asad
-->

# Title

| Field | Value |
|-------|-------|
| Author | Maifee Ul Asad |
| Status | Proposed \| Accepted \| Living document \| Superseded \| Deprecated |
| Date | YYYY-MM-DD |
| License | MIT |
```

The status and date are not ceremony. They are the only mechanism by which a
reader can tell whether a document is still trustworthy.

| Status | Means |
|--------|-------|
| Proposed | Under discussion, not binding |
| Accepted | Binding; code conforms or is wrong |
| Living document | Expected to change continuously (roadmap, risk register) |
| Superseded | Replaced; successor named in the header |
| Deprecated | No longer applies, nothing replaces it |

## Writing

- **Second person and imperative.** "Call `mua_world_spawn`", not "the user
  should call".
- **Tables for anything enumerable.** Prose for reasoning only.
- **State trade-offs.** Every architecture and design document has a section
  naming what the approach gives up. A document that lists only benefits does
  not pass review.
- **Cite measurements.** Any performance figure names the benchmark that
  produced it.
- **Cite sources.** Any idea taken from another project names the project, its
  URL and its licence.
- **No marketing language.** "Blazingly fast" means nothing; "50 M component
  reads per millisecond per core, see `bench-ecs`" means something.
- **Short sentences carry technical content better than long ones.**

## API documentation

Every public item carries a doc comment. `#![deny(missing_docs)]` makes this a
build failure rather than a review note.

A good item doc has, in order: one summary line; what it does; parameters whose
meaning is not obvious from the name; errors and when they occur; panics, if
any; a runnable example; and for anything on a hot path, its complexity and
allocation behaviour.

```rust
/// Spawns `count` entities sharing the component set of `archetype`.
///
/// Returns handles in spawn order. Entities exist immediately; this is not a
/// deferred structural change, because a fresh archetype has no in-flight
/// iteration to invalidate.
///
/// # Errors
/// Returns [`WorldError::CapacityExceeded`] if `count` would exceed the
/// configured entity limit.
///
/// # Performance
/// One allocation when the archetype table grows; amortized O(1) per entity.
/// Prefer this to repeated single spawns — see `bench-ecs/spawn_batch`.
///
/// # Examples
/// ```
/// # use mua_core::World;
/// let mut world = World::new();
/// let ids = world.spawn_batch::<(Position, Velocity)>(1000)?;
/// assert_eq!(ids.len(), 1000);
/// # Ok::<(), mua_core::WorldError>(())
/// ```
```

Examples are doctests. They compile and run under `make test`, which is the
mechanism that keeps documentation honest rather than aspirational.

## Repository READMEs

Every repository README answers, in this order:

1. What this repository is, in one sentence.
2. Where it sits in the layering, with a link to the architecture overview.
3. Its crates or modules, in a table with one-line descriptions.
4. How to build and test it.
5. Its status — what works and what does not. Stated plainly; an aspirational
   README is a lie with a build badge.
6. Links to `docs` for anything architectural.
7. Licence and author.

READMEs do not contain architecture. They link to it. Architecture in a README
is architecture that will drift.

## Diagrams

ASCII for structure and layering — it diffs, it is readable in a terminal, and
it cannot rot into a broken image link. SVG, checked in, for anything ASCII
cannot carry. Never an external image service.

## Release notes

Per release, in `docs/releases/<version>.md`, with sections: Added, Changed,
**Breaking**, Fixed, Performance, Known issues. The `Breaking` section is
present in every release even when empty — because under CalVer
([ADR-0004](../adr/0004-calver-release-scheme.md)) release notes are the only
place compatibility is communicated, so their absence cannot be ambiguous.

## Maintenance

- Documents are reviewed at each release; the date is updated only if the
  content actually changed. Bumping a date without a change defeats the point.
- A document describing something removed is marked `Deprecated`, not deleted.
  Links elsewhere must keep resolving.
- Broken internal links fail `make docs`.
