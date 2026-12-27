<!--
  SPDX-License-Identifier: MIT
  Copyright (c) 2026 Maifee Ul Asad
-->

# Performance model

| Field | Value |
|-------|-------|
| Author | Maifee Ul Asad |
| Status | Accepted |
| Date | 2026-12-27 |
| License | MIT |

"High performance" is not a property you can review for. It is a set of numbers
you either hit or miss. This document fixes those numbers.

---

## Reference hardware

Budgets below are stated against a mid-range 2026 desktop, because optimizing
for a flagship hides regressions that users feel.

| Class | Specification |
|-------|---------------|
| Baseline | 6-core x86-64, 16 GB RAM, discrete GPU with 8 GB VRAM, NVMe |
| Low | 4-core x86-64, 8 GB RAM, integrated GPU |
| High | 16-core x86-64, 32 GB RAM, 16 GB VRAM |

Every budget is measured on **Baseline** unless stated. Low is a correctness
target (it must run); High is a scaling target (it must use the extra cores).

---

## Frame budget

At 60 Hz the frame is 16.67 ms. We allocate it, and treat the allocation as a
contract:

| Phase | Budget | Notes |
|-------|--------|-------|
| Input and platform events | 0.2 ms | Main thread |
| Simulation (fixed step) | 4.0 ms | Parallel across workers |
| Transform and scene update | 1.0 ms | Bulk, parallel |
| Culling and visibility | 1.5 ms | GPU-driven once FR-26 lands |
| Command recording | 2.5 ms | Parallel across workers |
| GPU submit and present | 0.3 ms | Submit thread |
| Debug UI and profiler | 0.5 ms | Zero in release builds |
| **Headroom** | **6.6 ms** | Deliberately unallocated, for the game |

A subsystem that exceeds its budget in a benchmark does not merge. Headroom is
reserved for game code and is not available for engine features — the engine's
job is to leave room, not to fill it.

---

## Throughput targets

| Metric | Baseline target | Measured by |
|--------|-----------------|-------------|
| Entities simulated at 60 Hz | 1,000,000 with transform + velocity | `bench-ecs` |
| Query iteration | ≥ 50 M component-reads/ms/core, linear scaling to core count | `bench-ecs` |
| Entity spawn | ≥ 1 M/s batched | `bench-ecs` |
| Draw calls per frame | 50,000 without CPU bottleneck | `bench-render` |
| Job scheduling overhead | < 1 µs per job; < 200 ns for parallel-for chunks | `bench-jobs` |
| GPU particles | 10 M, both CUDA and portable backends | `bench-compute` |
| Asset load, cold cache | 500 MB/s from NVMe, memory-mapped runtime form | `bench-assets` |
| Engine startup to first frame | < 300 ms | `bench-startup` |

Some of these will turn out to be wrong. When one does, it gets revised in a
commit that says *why*, alongside the measurement that forced it — not quietly
lowered.

---

## Memory budget

| Allocation | Budget | Enforcement |
|------------|--------|-------------|
| Engine core, idle | < 32 MB | Asserted in `bench-startup` |
| Per-entity overhead (ECS bookkeeping) | ≤ 16 bytes | Compile-time `size_of` assertion |
| Transform component | 64 bytes (affine 3×4 + flags, cache-line aligned) | Compile-time assertion |
| Per-frame transient allocation | 0 bytes on the hot path | Allocator counter assertion |
| Render command buffer | 8 MB per worker, pre-reserved | Fixed arena |

The FluidX3D lesson applies: **every hot data structure documents its size and
access pattern in a doc comment, and asserts its size in a test.** A struct
that silently grows past a cache line is a performance regression that no
profiler will attribute correctly.

---

## Rules that follow from the budget

These are the design rules the numbers above imply. They are enforced in
review.

1. **No allocation in the frame loop.** Arenas are reserved at startup and
   reset per frame.
2. **No virtual dispatch per entity.** Polymorphism happens once per *batch*,
   at the seam, not once per element.
3. **Structure-of-arrays for anything iterated in bulk.** Array-of-structures
   is reserved for data touched as whole objects.
4. **Hot and cold data are separate components.** Fields read every frame never
   share a cache line with fields read once at spawn. (The PowerInfer lesson.)
5. **Parallel-for by default.** A system that cannot be parallelized documents
   why.
6. **No lock on the hot path.** Communication is by command buffer per worker,
   merged at an explicit sync point.
7. **No hidden synchronization with the GPU.** Anything that stalls the
   pipeline is named `*_blocking` and shows up in the profiler as a stall.

---

## Measurement discipline

- Benchmarks live beside the code they measure and run under `make bench`.
- Results are committed per release to `samples/benchmarks/<version>/` so that
  regressions across releases are visible in `git diff`, not only in memory.
- A performance claim in any document, README or release note **must** cite the
  benchmark that produced it. Uncited claims are removed in review.
- The built-in profiler (FR-53) exports chrome-trace format, so the engine's
  own measurements are inspectable with tools nobody has to build.

---

## First measurements — 2026-12-27

The budgets above were set from reasoning and prior art. These are the first
numbers measured on the actual codebase, from `make bench` in
[`samples`](https://github.com/MUAEngine/samples) on a 16-core x86-64 machine,
release build. They are recorded here **including where they contradict the
budget**, because a performance model that only records agreement is decoration.

| Metric | Budget | Measured | Verdict |
|--------|--------|----------|---------|
| Simulation, 1 M entities (transform + rotate), single thread | 4.0 ms | **19.7 ms** | **misses by 4.9×** |
| Simulation, 1 M entities, 15 workers | 4.0 ms | **5.4 ms** | misses by 1.35× |
| Parallel speedup, 15 workers | — | 3.59× | sublinear |
| Entity spawn, batched | ≥ 1 M/s | 9.2 M/s (109 ns each) | **meets** |
| Terrain generation, 9 409 vertices, 6 octaves | — | 1.04 ms | baseline |
| Software rasterization, 18 432 triangles at 640×400 | — | 6.4 ms | baseline |

### What these say

1. **The single-threaded path is five times over budget.** The per-entity cost
   is ~19.7 ns, against the ~4 ns the budget implies. This is the headline
   finding and it is exactly why `2027.01`'s exit criterion was "the numbers
   exist", not "the numbers are good".

2. **Parallelism helps but scales poorly** — 3.59× from 15 workers. The likely
   causes, in order of suspicion: the current `parallel_for` splits a fixed
   chunk size with no load balancing; the per-entity work (quaternion to matrix,
   then a 3×4 multiply) is arithmetic-heavy enough to be partly memory-bound at
   64 bytes per transform; and thread-scope setup is paid per dispatch rather
   than amortized across a frame.

3. **No conclusion about archetype vs sparse-set storage yet.** This workload
   never changes a component set, so it exercises iteration only — the case
   archetypes are best at. The storage question
   ([ADR-0006](../adr/0006-ecs-core-with-oop-seams.md)) stays open until a
   structural-change benchmark exists.

### What is not being changed

**The 4 ms budget stands.** It is not being relaxed to match the measurement.
The budget describes what the engine must achieve for its stated entity count;
missing it is a result, not a reason to move the target. It will be revised only
if the goal itself changes, and then with an ADR.

The measurements above will be re-run each release and committed to
`samples/benchmarks/<version>/`, so the gap either closes visibly or does not.

---

## Known unknowns

Stated so they are not mistaken for solved problems:

- The 1 M-entity target is plausible for transform + velocity and almost
  certainly wrong for 1 M entities with *physics*. The physics budget is
  undefined until a physics approach is chosen (risk R4). Note that as of
  2026-12-27 it is not yet met even *without* physics — see the measurements
  above.
- No budget exists for audio, because no audio design exists.
- WebAssembly will not meet these numbers and will need its own budget table
  when it becomes a target.
