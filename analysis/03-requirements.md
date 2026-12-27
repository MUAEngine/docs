<!--
  SPDX-License-Identifier: MIT
  Copyright (c) 2026 Maifee Ul Asad
-->

# Requirements

| Field | Value |
|-------|-------|
| Author | Maifee Ul Asad |
| Status | Accepted |
| Date | 2026-12-27 |
| License | MIT |

Requirement IDs are stable and permanent. A requirement that is dropped is
marked `withdrawn`, never deleted, so that references to it stay meaningful.

Priority: **M** = must have for the first milestone, **S** = should have,
**C** = could have, **W** = won't have this cycle.

---

## Functional requirements

### Core runtime

| ID | Requirement | Pri |
|----|-------------|-----|
| FR-01 | Entity–component storage with archetype-based layout and stable entity identifiers that survive component changes | M |
| FR-02 | A job system with work-stealing, parallel-for, and explicit dependency edges between jobs | M |
| FR-03 | A frame graph: per-frame work expressed as a dependency graph, resolved and scheduled, not a hardcoded phase list | M |
| FR-04 | Deterministic fixed-timestep simulation decoupled from variable-rate rendering | M |
| FR-05 | Arena, pool and stack allocators with per-subsystem budgets and leak reporting in debug builds | M |
| FR-06 | SIMD-aware math library: vectors, matrices, quaternions, affine transforms, with scalar fallback | M |
| FR-07 | Hierarchical transforms with a cached world-matrix pass computed in bulk | M |
| FR-08 | Asset system: load, reference-count, hot-reload, and resolve dependencies between assets | M |
| FR-09 | Event and message bus with typed channels, no allocation on the hot path | S |
| FR-10 | Reflection over components sufficient for serialization and editor inspection | S |
| FR-11 | Scene serialization to a human-diffable text form and a fast binary form | S |
| FR-12 | Time control: pause, single-step, time scaling, and frame capture | S |

### Rendering

| ID | Requirement | Pri |
|----|-------------|-----|
| FR-20 | RHI abstraction over Vulkan, Metal and D3D12 with explicit resource lifetimes | M |
| FR-21 | Command-buffer recording from multiple threads | M |
| FR-22 | Automatic resource state and barrier tracking in the frame graph | M |
| FR-23 | Bindless descriptor model where the device supports it, with a bound fallback | S |
| FR-24 | Physically based forward+ renderer with clustered light culling | S |
| FR-25 | Shader pipeline: author once, compile per backend, cache compiled artifacts on disk | M |
| FR-26 | GPU-driven culling and indirect draw submission | C |

### Compute

| ID | Requirement | Pri |
|----|-------------|-----|
| FR-30 | Compute device abstraction with CUDA as the reference backend | M |
| FR-31 | A portable compute backend (compute shaders via the RHI) available on every tier-1 platform | M |
| FR-32 | Explicit host↔device transfer with async copy and pinned staging buffers | M |
| FR-33 | GPU particle system as the first proof of the compute path | S |
| FR-34 | No feature may be CUDA-only; every kernel has a portable equivalent | M |

### Platform

| ID | Requirement | Pri |
|----|-------------|-----|
| FR-40 | Window, input and event abstraction for Linux (Wayland + X11), Windows and macOS | M |
| FR-41 | Filesystem and virtual-filesystem layer with mountable archives | M |
| FR-42 | High-resolution timers and per-platform thread affinity control | S |
| FR-43 | Gamepad input with hot-plug | S |
| FR-44 | Android and WebAssembly targets | W |

### Interfaces and tooling

| ID | Requirement | Pri |
|----|-------------|-----|
| FR-50 | Stable C ABI (`mua_*`) covering engine lifecycle, world mutation and rendering submission | M |
| FR-51 | Extension SDK: load a shared library, register systems and components, with a version handshake | S |
| FR-52 | Immediate-mode debug UI producing backend-agnostic draw commands | M |
| FR-53 | Built-in profiler: per-job CPU timings, GPU timestamps, memory by subsystem, exportable as a trace | M |
| FR-54 | `make` targets covering build, test, bench, format, lint, docs and a full local `ci` | M |
| FR-55 | Editor application built strictly against public API | C |

---

## Non-functional requirements

| ID | Requirement | How it is verified |
|----|-------------|--------------------|
| NFR-01 | Clean checkout to running sample in one command, under 10 minutes | Timed on a clean container per release |
| NFR-02 | Incremental rebuild of one core file under 10 seconds | Benchmarked in `make bench-build` |
| NFR-03 | Zero `unsafe` outside designated FFI and allocator modules | `#![forbid(unsafe_code)]` where applicable; audited list in `core` |
| NFR-04 | No allocation in the per-frame hot path | Allocator counters asserted in tests |
| NFR-05 | All public API items documented | `#![deny(missing_docs)]` |
| NFR-06 | Deterministic simulation: identical inputs produce bit-identical state on one platform | Replay test in `samples` |
| NFR-07 | No credential, key or personal data in any public repository | Pre-push scan, documented in security policy |
| NFR-08 | Every release reproducible from its tag | Release process checklist |
| NFR-09 | Tier-1 platforms pass the full suite before a release is tagged | Release process checklist |
| NFR-10 | Every structural decision traceable to an ADR | Review requirement |
| NFR-11 | Benchmarks accompany each subsystem at merge time, not later | Review requirement |
| NFR-12 | Engine core links without a graphics API present (headless) | Headless build target in `make ci` |

---

### Procedural generation

See [procedural generation](09-procedural-generation.md) for the reasoning.

| ID | Requirement | Pri |
|----|-------------|-----|
| FR-70 | Deterministic PRNG with a fixed, documented algorithm and splittable streams | M |
| FR-71 | Coherent noise, 1D–3D, as a pure function of seed and coordinate | M |
| FR-72 | Fractal noise with configurable octaves, frequency, persistence, lacunarity | M |
| FR-73 | Mesh construction with correct normal generation and validation | M |
| FR-74 | Chunked generation whose seams match whole-field generation exactly | M |
| FR-75 | Gradient (simplex) noise, alongside value noise rather than replacing it | S |
| FR-76 | GPU-accelerated noise through the compute abstraction | C |
| FR-77 | Chunk streaming with budget and eviction policy | C |
| FR-78 | Erosion, biome and river generation | W |

---

## Explicitly deferred

Networking (FR-60+), scripting bindings beyond the raw ABI, console backends,
terrain, navmesh and animation state machines. These IDs are reserved so the
numbering does not shift when they arrive.
