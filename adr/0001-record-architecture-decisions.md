<!--
  SPDX-License-Identifier: MIT
  Copyright (c) 2026 Maifee Ul Asad
-->

# ADR-0001: Record architecture decisions

| Field | Value |
|-------|-------|
| Author | Maifee Ul Asad |
| Status | Accepted |
| Date | 2026-12-27 |
| Supersedes | — |
| Superseded by | — |

## Context

MUA Engine is being built by a very small team — currently one person — over a
long horizon, with an explicit goal of documenting everything (G6) and an
explicit risk of having no bus factor (R9).

Engine architecture decisions are unusually expensive to reverse. The choice of
storage layout, threading model or graphics abstraction propagates into every
subsequent file. Six months later the *reasoning* behind such a choice is gone
even from the head of the person who made it, and the choice gets re-litigated
from scratch, or worse, quietly violated because nobody remembers it was a
decision at all.

## Decision

Every structural decision is recorded as an architecture decision record in
`docs/adr/`, numbered sequentially, following
[`0000-template.md`](0000-template.md).

ADRs are **append-only**. A decision that changes gets a new ADR that
supersedes the old one; the old one keeps its original text and gains a
`Superseded by` header. We do not edit history to look wiser than we were.

A decision is "structural" if it constrains code that has not been written yet.
Choosing a log format is not structural. Choosing where `unsafe` is permitted
is.

The format is Michael Nygard's, with two additions: an explicit **Alternatives
considered** section (a decision with no rejected alternatives was not a
decision), and a **Revisiting** section stating what would have to change for
the decision to be worth reopening.

## Alternatives considered

| Alternative | Why rejected |
|-------------|--------------|
| A single `ARCHITECTURE.md` kept current | Loses history, which is the entire point. Reading it tells you the current state, never why. |
| Decisions in commit messages | Not discoverable. Nobody greps six years of log to learn why storage is columnar. |
| Decisions in issues and pull requests | Hosted on a platform, not in the repository; disappears with the platform and is not available offline. |
| A project wiki | Drifts from the code it describes, cannot be reviewed alongside a change. |
| No record at all | The default, and the reason most projects cannot explain themselves. |

## Consequences

### Positive
- Reasoning survives the person who had it, which directly mitigates R9.
- New contributors can read the decisions instead of inferring them.
- Reviewers have an objective standard: does this change conform to an accepted
  ADR, or does it need a new one?
- Reversing a decision becomes a deliberate, visible act.

### Negative
- Writing an ADR is friction, and friction gets skipped under pressure.
- An ADR corpus that goes stale is actively misleading (R7).
- Numbering is a tiny coordination point between concurrent changes.

### Neutral
- The corpus will contain decisions that turned out to be wrong. That is
  intended, not a defect.

## Revisiting

Not expected. If ADRs are being skipped in practice, the correct response is to
find out why they are too expensive to write — not to abandon the record.
