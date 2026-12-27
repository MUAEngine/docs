<!--
  SPDX-License-Identifier: MIT
  Copyright (c) 2026 Maifee Ul Asad
-->

# ADR-0006: Data-oriented ECS core with object-oriented seams

| Field | Value |
|-------|-------|
| Author | Maifee Ul Asad |
| Status | Accepted |
| Date | 2026-12-27 |
| Supersedes | — |
| Superseded by | — |

> **Amended by [ADR-0009](0009-compile-time-polymorphism.md).** The dispatch
> guidance below — specifically the "once per entity vs. once per subsystem"
> test — is superseded: compile-time polymorphism makes seams free at runtime,
> so generics are the default. The **data-layout** conclusions in this document
> stand unchanged.

## Context

The project brief asks for two things that are in tension, and the tension is
real rather than terminological:

- **Object-oriented design**, as the organizing principle.
- **State-of-the-art performance**, on modern hardware.

On a 2026 CPU, a main-memory access costs on the order of 200–300 cycles while
an L1 hit costs 4. That single ratio is what makes the classical engine object
model — a hierarchy of `GameObject` subclasses, each heap-allocated, each
reached through a pointer, each `Update()` called through a vtable — the single
largest performance mistake available. Iterating 100,000 such objects is
100,000 potential cache misses plus 100,000 indirect branches, and the
*behaviour* is usually a handful of instructions. The machine spends its life
waiting.

Every engine that has solved this — and the surveyed C++ engines are all
partway through solving it — has converged on the same answer: separate data
from behaviour, store data columnar, process it in bulk.

So the decision is not "OOP or not". It is: *where* does object orientation
earn its keep, and where does it cost more than it returns?

## Decision

**Hot paths are data-oriented. Seams are object-oriented.** Both, deliberately,
in different places.

### Data-oriented, in the core

1. **Components are plain data.** No methods, no vtable, no inheritance, no
   constructor logic. A component is a `struct` of fields.
2. **Archetype storage.** Entities with the same component set share a table;
   each component type is a contiguous column (structure-of-arrays). Query
   iteration is a linear walk — no pointer chasing, no per-entity branch.
3. **Systems are functions over spans.** A system receives slices of columns
   and processes them in bulk. Polymorphism, if any, happens once per batch.
4. **Identity is a generational handle,** `(index, generation)`, never a
   pointer. A stale handle resolves to `None` rather than reading freed memory.
5. **Structural change is deferred.** Adding or removing a component moves a
   row between tables; systems record such changes into a command buffer
   applied at an explicit sync point.
6. **Hot and cold fields are separate components.** Data read every frame never
   shares a cache line with data read once at spawn.

### Object-oriented, at the seams

Object orientation governs every place where an implementation is
*substitutable*. Concretely, each of these is encapsulated state behind a
narrow interface:

| Seam | Interface | Implementations |
|------|-----------|-----------------|
| Graphics device | `trait Device` | Vulkan, Metal, D3D12, null |
| Compute device | `trait ComputeDevice` | CUDA, RHI-compute, CPU |
| Platform surface | `trait Surface` | Wayland, X11, Win32, Cocoa |
| Virtual filesystem | `trait Mount` | directory, archive, memory |
| Asset loader | `trait Loader<T>` | one per asset type |
| Extension | C ABI vtable | any shared library |
| Profiler sink | `trait TraceSink` | in-memory, chrome-trace, stdout |

This is object orientation in the sense that actually matters — Parnas's
information hiding and Liskov substitutability: a caller depends on an
interface, not an implementation, and any conforming implementation can be
substituted without the caller's knowledge. Dispatch happens once per
subsystem, per frame, or per asset — never once per entity.

What we specifically do **not** do: inheritance hierarchies of game objects,
virtual `Update()` on per-entity types, or a base class from which engine
concepts descend.

### The rule a reviewer can apply

> Is this dispatched once per *entity*, or once per *subsystem*?
> Per entity → data-oriented, no vtable, columnar.
> Per subsystem → interface, encapsulation, polymorphism welcome.

## Alternatives considered

### Classical OOP scene graph with virtual Update
The literal reading of "follow OOP". Familiar to every game programmer,
excellent for tooling and serialization via reflection, and the model most
tutorials assume.

Rejected on arithmetic, not taste: it cannot reach the entity counts in the
[performance model](../analysis/06-performance-model.md) — a million entities
at 60 Hz is roughly 16 ns per entity per frame, which does not survive a cache
miss, let alone a virtual call plus a cache miss. This option is incompatible
with G1, and G1 was not negotiable.

### Pure ECS with no interfaces anywhere
Internally consistent and maximally fast. Rejected because it makes backends
non-substitutable, which breaks the three-graphics-API requirement (FR-20) and
the extension model (FR-51), and because it would make the editor impossible to
build against a stable surface. Some polymorphism is load-bearing.

### Entity-component without systems (components own behaviour)
The Unity `MonoBehaviour` model: components are objects with `Update()`.
Rejected for the same arithmetic as the scene graph, with the additional
problem that it makes parallel scheduling intractable — the scheduler cannot
know what a component's `Update()` will touch.

### Archetype vs. sparse-set storage
A genuine engineering toss-up within the data-oriented family. Sparse sets
(as in EnTT) make structural change cheap and iteration slightly slower;
archetypes make iteration optimal and structural change expensive. We chose
archetypes because the performance model's dominant workload is bulk iteration
of stable entities, and because deferred structural change (point 5) blunts
the main drawback. **This is the most likely of these decisions to be revisited
after measurement** — and it is the reason `bench-ecs` is an exit criterion for
the `2027.01` milestone rather than a later nicety.

## Consequences

### Positive
- Linear memory access on hot paths, which is what the hardware rewards.
- Parallelism is tractable: because systems declare their component access, the
  scheduler can derive the dependency graph and reject conflicting writers at
  startup. Data races become a scheduling error, not a heisenbug.
- Serialization and reflection are straightforward over plain-data components.
- Backends and extensions remain substitutable where that matters.
- The engine is testable headless, because the device seam has a null
  implementation.

### Negative
- **Structural change is slow.** Workloads that constantly add and remove
  components will be slower than in a naive object model. This is the direct
  cost of choosing archetypes.
- **Deferred mutation surprises people.** "Why isn't my component there yet?"
  is a real and recurring confusion, and no amount of documentation fully fixes
  it.
- Unfamiliar to contributors who learned engines through Unity or Unreal's
  older model. The learning curve is real.
- Relationships between entities (parent/child, references) are more awkward
  than with pointers, and hierarchical transforms need an explicit bulk pass.
- "We follow OOP" is now a statement requiring a paragraph of explanation
  rather than a word. This document is that paragraph.

### Neutral
- The architecture resembles Bevy, Flecs and EnTT more than it resembles the
  C++ engines surveyed. That is convergent evolution, not imitation.

## Revisiting

Two distinct triggers:

1. **Storage strategy** — revisit after `bench-ecs` lands in `2027.01`. If
   measured workloads turn out to be structural-change-dominated rather than
   iteration-dominated, sparse-set storage becomes the better choice and
   deserves a superseding ADR.
2. **The overall model** — revisit only if the performance goals in G1 are
   formally relaxed. The data-oriented core exists to serve those numbers; if
   the numbers change, the justification changes with them.
