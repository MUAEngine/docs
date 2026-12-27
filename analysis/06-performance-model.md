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

## Known unknowns

Stated so they are not mistaken for solved problems:

- The 1 M-entity target is plausible for transform + velocity and almost
  certainly wrong for 1 M entities with *physics*. The physics budget is
  undefined until a physics approach is chosen (risk R4).
- No budget exists for audio, because no audio design exists.
- WebAssembly will not meet these numbers and will need its own budget table
  when it becomes a target.
