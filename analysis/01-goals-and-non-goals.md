<!--
  SPDX-License-Identifier: MIT
  Copyright (c) 2026 Maifee Ul Asad
-->

# Goals and non-goals

| Field | Value |
|-------|-------|
| Author | Maifee Ul Asad |
| Status | Accepted |
| Date | 2026-12-27 |
| License | MIT |

A goal is something we will trade other things away to get. A non-goal is
something we will decline even when it is requested, until an ADR changes it.
Anything not listed is simply undecided.

---

## Goals

### G1 — Performance that is measured, not asserted
Every subsystem ships with a benchmark before it ships with features. Claims
about speed are backed by numbers in [`samples`](https://github.com/MUAEngine/samples),
reproducible on commodity hardware. Budgets live in the
[performance model](06-performance-model.md).

### G2 — Pleasant to work with
Concretely testable: a developer who has never seen the repository can go from
`git clone` to a running sample in **one command and under ten minutes** on a
supported platform. Error messages name the fix, not just the failure. The API
is discoverable without reading the source.

### G3 — Genuinely cross-platform
Linux, Windows and macOS are tier 1 from the start — not "Linux plus two ports
we fix later". A platform is tier 1 only when the full test suite passes on it
and a maintainer can run it locally.

### G4 — Embeddable
The engine is a library behind a stable C ABI. It must be possible to drive it
from a host application's own event loop, and to link only the subsystems a
project actually uses.

### G5 — GPU compute as a first-class citizen
Simulation workloads (particles, fluids, cloth, broad-phase culling) target a
compute abstraction, with CUDA as the reference backend and a portable fallback
everywhere else. Not an extension; part of the core design.

### G6 — Everything documented
Every public API has documentation. Every structural decision has an ADR. Every
release has notes. Documentation lands in the same change as the code, not
afterwards.

### G7 — Predictable, date-based releases
Releases are cut on a calendar, versioned `YYYY.MM.PATCH`, and never retimed to
wait for a feature. See [versioning](../process/versioning.md).

### G8 — Nothing secret in public
Public repositories contain no credentials, no personal data, no private keys,
no internal endpoints. Enforced by policy, by `.gitignore`, and by a local
pre-push scan. See [security policy](../process/security.md).

### G9 — Programming-first, with procedural generation built in
Code is the authoritative description of content, not a scene file. Procedural
generation lives in the core runtime, and every generator is a pure function of
its seed — same seed, bit-identical output, on every thread and platform. A
world is storable as eight bytes. See
[procedural generation](09-procedural-generation.md).

---

## Non-goals

### N1 — Competing with Unity or Unreal on feature breadth
We will not chase feature parity. A small engine that does a few things
excellently beats a large engine that does everything adequately, for the kind
of project this serves.

### N2 — Console platforms (for now)
PlayStation, Xbox and Switch support requires NDA'd SDKs that cannot live in a
public repository. Deliberately out of scope. The RHI is designed so a console
backend *could* be added in a private repository later.

### N3 — A bespoke scripting language
We will not design a new language. Scripting is served by embedding an existing
one through the C ABI. Candidates are evaluated later; none is in scope now.

### N4 — Proprietary asset formats
We consume open formats — glTF 2.0, KTX2/Basis, USD, Ogg/Opus — and compile
them to an internal runtime-optimized form. We do not invent an authoring
format and we do not require a conversion tool to get started.

### N5 — Visual scripting and a full editor, initially
The [`gui`](https://github.com/MUAEngine/gui) repository starts as inspection
and debug tooling. A full scene editor is a later milestone, not a founding
requirement.

### N6 — Hosted CI
Not for cost reasons alone: local reproducible verification is a better
engineering property than a green badge. `make ci` must be runnable by any
contributor. See [ADR-0005](../adr/0005-no-github-actions-local-ci.md).

### N7 — Backwards compatibility before `2027.01`
Until the first tagged milestone the ABI, API and on-disk formats may break
without notice. Pretending otherwise would be dishonest and would freeze bad
decisions in place.

### N8 — Networking and multiplayer
Entirely out of scope for the first year. Mentioned here only to make the
omission explicit rather than accidental.

---

## How to change this document

Goals and non-goals are not opinions to be relitigated in review comments. To
change one, open an ADR that states the new position, what it costs, and what
it supersedes.
