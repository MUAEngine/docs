<!--
  SPDX-License-Identifier: MIT
  Copyright (c) 2026 Maifee Ul Asad
-->

# ADR-0004: Date-based release versioning

| Field | Value |
|-------|-------|
| Author | Maifee Ul Asad |
| Status | Accepted |
| Date | 2026-12-27 |
| Supersedes | — |
| Superseded by | — |

## Context

A versioning scheme has to be chosen before the first tag, because changing it
afterwards is disruptive.

Semantic versioning answers "is this upgrade safe?". That question is only
answerable when a project has a stable public API with a meaningful notion of a
breaking change. MUA Engine does not have one yet, and non-goal N7 says it will
not before `2027.01`. Under SemVer a project in that state either sits at
`0.x` forever — where the scheme conveys nothing — or burns major versions on
routine churn.

There is also a second question SemVer cannot answer and which matters more for
an engine: **how old is this?** A user reporting a bug against `1.4.2` tells us
nothing about whether that is three weeks or three years of drift.

## Decision

Calendar versioning: **`YYYY.MM.PATCH`**.

- `YYYY` — four-digit year
- `MM` — zero-padded month of the release
- `PATCH` — zero-based counter within that month

Examples: `2026.12.0` (first release), `2027.01.0`, `2027.01.1` (a fix in the
same month), `2027.03.0`.

Rules:

1. All repositories in the organization share one version. They are released
   together.
2. Tags are `v2027.01.0`, annotated and pushed.
3. **The calendar is fixed; scope moves.** A feature that is not ready is cut
   from the release. The release date is never moved to wait for a feature.
4. Breaking changes are communicated by **release notes and a migration
   section**, not by a version digit. Every release states whether it breaks
   compatibility, in a `Breaking` section that is present even when empty.
5. The C ABI carries its own independent integer, `mua_abi_version()`, which
   increments only on an actual ABI break. This is the compatibility signal
   consumers check — the only one they can check mechanically.
6. Pre-`2027.01` releases are unstable by policy (N7).

## Alternatives considered

| Alternative | Why rejected |
|-------------|--------------|
| SemVer `MAJOR.MINOR.PATCH` | Requires a stable API we have deliberately not committed to (N7). Would mean `0.x` indefinitely, which signals nothing, or major-version inflation. |
| `YYYY.MM.DD` | Forbids two releases on one day, and the day adds precision nobody needs. |
| `YY.MM.PATCH` (Ubuntu style) | Saves two characters, loses unambiguity. Not worth it. |
| `YYYY.PATCH` | Loses the month, which is the most useful part — "how stale is this" at a glance. |
| Per-repository independent versions | Makes "which versions work together" a matrix nobody will maintain. Contradicts the single-release discipline polyrepo needs (ADR-0003). |

## Consequences

### Positive
- The version states the release's age, which is what people actually need when
  triaging a report.
- Predictable cadence; no incentive to delay a release for a feature.
- No argument about whether a change is "major". That argument consumes real
  time on SemVer projects.
- One version across twelve repositories removes the compatibility matrix.

### Negative
- **Tooling that assumes SemVer will complain.** Cargo in particular wants
  SemVer, so crate versions published to a registry would need a parallel
  SemVer track if we ever publish there. Currently we do not; this is a
  deferred problem and an honest one.
- Compatibility is not machine-readable from the version. Partly offset by
  `mua_abi_version()`, but a consumer still has to read release notes.
- A month with no release leaves a gap in the sequence, which can look like a
  missing release.

### Neutral
- Release notes become load-bearing rather than optional. Given G6, that is a
  cost we were paying anyway.

## Revisiting

Reopen when the public API stabilizes — realistically after `2027.12` — at
which point a dual scheme becomes attractive: CalVer for releases, and SemVer
on published crates. That would be a new ADR, not an edit to this one.
