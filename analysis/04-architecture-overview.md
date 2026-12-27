<!--
  SPDX-License-Identifier: MIT
  Copyright (c) 2026 Maifee Ul Asad
-->

# Architecture overview

| Field | Value |
|-------|-------|
| Author | Maifee Ul Asad |
| Status | Accepted |
| Date | 2026-12-27 |
| License | MIT |

---

## Layering

Layers depend strictly downward. A dependency that points upward is a bug, and
`make lint` fails on it.

```
 L5  tools      │ editor, asset compiler, profiler viewer   │ gui, samples
 L4  framework  │ scene, rendering features, compute passes │ core, render
 L3  subsystems │ render (RHI), compute, audio, input       │ core
 L2  core       │ ECS, jobs, frame graph, assets, math, mem │ platform, native
 L1  platform   │ window, filesystem, time, threads         │ native
 L0  native     │ C/C++/CUDA kernels, vendor glue, C ABI    │ —
```

The **stable C ABI** (`mua_abi`) is a horizontal cut, not a layer: it re-exports
a curated surface of L2–L4 to foreign callers.

---

## The four invariants

Everything else is negotiable. These are not.

**I1 — Data is separate from behaviour.**
Components are plain data with no methods and no vtable. Systems are functions
over spans of components. This is what makes bulk processing, parallelism and
serialization tractable at once.

**I2 — Subsystems communicate by command, not by call.**
`core` does not call into `render`. It appends to a command stream that
`render` consumes. Same for `gui → render` and `core → compute`. This is the
Nuklear lesson and it is what keeps the layering honest and the threading sane.

**I3 — Ownership is explicit and single.**
Every resource has exactly one owner. Sharing is by handle (a generational
index), never by raw pointer. A handle whose generation is stale resolves to
`None` instead of a dangling read.

**I4 — No feature may exist on only one backend.**
A CUDA kernel without a portable fallback, or a Vulkan feature without a Metal
and D3D12 story, is not a feature. It is a prototype, and it lives behind an
experimental flag.

---

## Subsystem sketches

### ECS and storage (`core`)

Archetype storage: entities with identical component sets share a table, each
component a contiguous column.

- Iteration over a query is a linear walk over columns — no pointer chasing,
  no per-entity branch.
- Structural change (adding or removing a component) moves a row between
  tables. This is the expensive operation, so it is **deferred**: systems
  record structural changes into a command buffer that is applied at an
  explicit sync point between frame-graph stages.
- Entity IDs are `(index, generation)`. Despawn bumps the generation, so stale
  IDs are detectable rather than dangerous (I3).

### Job system (`core`)

A work-stealing pool, one worker per physical core minus one for the main
thread. Jobs declare their inputs and outputs as component-set access
(read/write per component type); the scheduler derives the dependency graph
from those declarations and refuses to run two writers of the same component
concurrently. Data races become a scheduling error at startup rather than a
heisenbug at runtime.

### Frame graph (`core` + `render`)

A frame is declared, then compiled, then executed:

1. **Declare** — passes register the resources they read and write.
2. **Compile** — cull passes whose outputs nobody consumes, compute resource
   lifetimes, alias transient memory, insert barriers and layout transitions.
3. **Execute** — record command buffers in parallel and submit.

This gets us FR-22 (automatic barriers) without hand-written synchronization
at every call site, which is where most Vulkan bugs come from.

### RHI (`render`)

A thin, explicit abstraction — closer to Vulkan than to OpenGL, because
abstracting *up* from a modern API loses less than emulating a modern API on
top of an old abstraction.

- `mua-rhi` — traits and types only, no backend dependency.
- `mua-rhi-vulkan`, `mua-rhi-metal`, `mua-rhi-d3d12` — one crate each, each
  feature-gated and independently absent.
- Backend selection is runtime, from a ranked candidate list with explicit
  fallback and a logged explanation of the choice.

### Compute (`core` + `native`)

Kernels are authored once against a device abstraction with two backends: CUDA
(reference, highest performance) and RHI compute shaders (portable, mandatory).
Buffers declare their residency — host, device, or host-visible device — once at
creation; transfers are explicit and asynchronous, and the frame graph knows
about them so copies overlap with compute.

### Assets (`core`)

Source assets are open formats (glTF, KTX2, Ogg). An offline compiler produces
a runtime form that is memory-mappable and needs no parsing at load. The
runtime loads only the runtime form. The compiler is a tool, never a runtime
dependency — but the runtime can also ingest source formats in development
builds, so that getting started needs no pipeline step (G2).

### Extensions (`extensions`)

A shared library exporting a single registration entry point, loaded through
the C ABI with an ABI-version handshake. Extensions can register components,
systems and asset loaders. They cannot reach into engine internals; they see
exactly the ABI surface and nothing more.

---

## Where object orientation lives

Per [ADR-0006](../adr/0006-ecs-core-with-oop-seams.md), object-oriented design
governs the **seams** — the places where implementations are substitutable:

| Seam | Interface | Implementations |
|------|-----------|-----------------|
| Graphics device | `trait Device` | Vulkan, Metal, D3D12, null |
| Compute device | `trait ComputeDevice` | CUDA, RHI-compute, CPU |
| Platform window | `trait Surface` | Wayland, X11, Win32, Cocoa |
| Virtual filesystem | `trait Mount` | directory, archive, memory, network |
| Asset loader | `trait Loader<T>` | per asset type |
| Extension | C ABI vtable | any shared library |
| Profiler sink | `trait TraceSink` | in-memory, chrome-trace, stdout |

Each is encapsulated state behind a narrow interface, substitutable without the
caller's knowledge — Parnas-style information hiding and Liskov substitution.
What we do *not* do is build inheritance hierarchies of game objects.

---

## Threading model

| Thread | Responsibility |
|--------|----------------|
| Main | Platform events, window, input polling, frame graph submission |
| Worker pool | All simulation and command recording; `N_physical − 1` threads |
| Render submit | Queue submission and presentation |
| IO | Asset loading and streaming; blocking calls are confined here |

Simulation frame *N* and render frame *N−1* overlap by double-buffering the
render-visible component data. The simulation never waits on the GPU.

---

## What this architecture gives up

Stated plainly, because an architecture document that lists only benefits is
marketing:

- **Structural changes are slow.** Archetype storage trades per-entity
  mutability for iteration speed. Workloads that constantly add and remove
  components will be slower than in a naive object model.
- **Deferred mutation is harder to read.** "Why didn't my component appear
  immediately?" is a real cost of I1 and the command-buffer model, and it will
  confuse newcomers.
- **The frame graph is upfront complexity.** For a single triangle it is
  absurd overhead. It pays off only past a certain scene complexity.
- **Explicit RHI is verbose.** Drawing a quad takes more code than in OpenGL.
  We mitigate with high-level helpers in L4, not by weakening L3.
- **Two compute backends is double the work** and a permanent tax on every
  kernel (I4). Accepted deliberately: the alternative is a CUDA-only engine
  that only works on one vendor's hardware.
