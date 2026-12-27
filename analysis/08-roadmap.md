<!--
  SPDX-License-Identifier: MIT
  Copyright (c) 2026 Maifee Ul Asad
-->

# Roadmap

| Field | Value |
|-------|-------|
| Author | Maifee Ul Asad |
| Status | Living document |
| Date | 2026-12-27 |
| License | MIT |

Milestones are named by their target release, which is a calendar version
(`YYYY.MM.PATCH` — see [versioning](../process/versioning.md)). **Releases ship
on the calendar; scope is what moves.** A feature that is not ready is cut from
the release, never the other way round.

Every milestone must end in something a person can run. A milestone that
delivers only infrastructure has failed, regardless of how much infrastructure
it delivered (risk R1).

---

## `2026.12` — Foundation · *shipped 2026-12-27*

Documentation and structure, no runtime.

- [x] Organization and repository set created
- [x] Prior-art survey with upstream citations
- [x] Goals, non-goals, requirements, architecture, performance model, risks
- [x] Architecture decision records 0001–0008
- [x] Coding, documentation and design standards
- [x] Versioning, release, branching and security process
- [x] Private `claude` repository: reproducible development environment
- [x] Private `secrets` repository: encrypted-at-rest key handling

**Runnable artifact:** none. This is the only milestone permitted that
exemption, and only because its deliverable is the reasoning itself.

---

## `2027.01` — Spin the wheel

The smallest possible vertical slice, top to bottom, to put real load on the
abstractions before they calcify (risk R10).

- [ ] `build`: Makefile orchestration, CMake toolchains, `make doctor`
- [ ] `core`: arena allocator, SIMD math, generational handle table
- [ ] `core`: minimal archetype ECS — spawn, despawn, query, deferred structural change
- [ ] `core`: work-stealing job pool with parallel-for
- [ ] `native`: Linux platform shim (window, input, time) behind the C ABI
- [ ] `render`: `mua-rhi` traits, `null` backend only
- [ ] `samples`: `spin` — 100,000 entities rotating, headless, timed

**Runnable artifact:** `make run-spin` prints a frame-time histogram for
100,000 entities. No pixels yet, deliberately — this milestone tests the core,
and adding a GPU would hide which half is slow.

**Exit criterion:** `bench-ecs` and `bench-jobs` produce numbers. They do not
have to be good numbers. They have to exist, so that
[the performance model](06-performance-model.md) stops being a guess.

---

## `2027.03` — First triangle

- [ ] `render`: Vulkan backend — device, swapchain, pipeline, command recording
- [ ] `render`: frame graph — declare, compile, execute; automatic barriers
- [ ] `core`: shader compilation to SPIR-V with an on-disk artifact cache
- [ ] `gui`: immediate-mode core emitting backend-agnostic draw commands
- [ ] `core`: profiler with chrome-trace export
- [ ] `samples`: `triangle`, and `cubes` — 50,000 instanced draws

**Runnable artifact:** a window with geometry in it, a debug overlay, and a
profiler trace you can open.

**Exit criterion:** the frame graph has survived a real barrier bug. If nothing
broke, the sample was too simple.

---

## `2027.06` — Compute and assets

- [ ] `core`: compute device abstraction; RHI-compute portable backend
- [ ] `native`: CUDA reference backend, optional, parity-checked against portable
- [ ] `core`: asset system — load, refcount, hot-reload, dependency resolution
- [ ] `tools`: asset compiler for glTF 2.0 and KTX2 to the runtime form
- [ ] `core`: virtual filesystem with mountable archives
- [ ] `samples`: `particles` — 10 M GPU particles on both compute backends

**Runnable artifact:** a particle demo that runs identically with and without
CUDA present, and reports which backend it chose and why.

**Exit criterion:** invariant I4 has been tested, not merely asserted — the
same kernel produces the same result on both backends.

---

## `2027.09` — Cross-platform

- [ ] `native`: Windows platform shim; `render`: D3D12 backend
- [ ] `native`: macOS platform shim; `render`: Metal backend
- [ ] `build`: cross-compilation toolchain files for all tier-1 targets
- [ ] `extensions`: extension SDK with ABI version handshake
- [ ] `docs`: embedding guide for foreign-language hosts
- [ ] `samples`: every prior sample passing on all three tier-1 platforms

**Runnable artifact:** the same sample binary set, built and verified on Linux,
Windows and macOS.

**Exit criterion:** tier-1 means tier-1 per [goal G3](01-goals-and-non-goals.md)
— the full suite passes on each, verified locally before the tag.

---

## `2027.12` — Usable

- [ ] `render`: PBR forward+ with clustered light culling
- [ ] `core`: scene serialization, text and binary
- [ ] `core`: reflection sufficient for editor inspection
- [ ] `gui`: inspector and scene debugger built strictly on public API
- [ ] `docs`: complete API reference and a getting-started tutorial
- [ ] `samples`: a small but complete playable sample game

**Runnable artifact:** a game. Small, but finished.

**Exit criterion:** someone who is not the author clones the repository and
reaches a running sample in under ten minutes, measured
(NFR-01). Until that has actually been observed on someone else's machine,
goal G2 is unproven.

---

## Beyond

Not scheduled, listed so the omissions are deliberate rather than forgotten:
physics (pending R4), audio, animation, networking (N8), Android and
WebAssembly (FR-44), a full scene editor (N5), scripting bindings (N3),
console backends (N2).

---

## How this document changes

At each release, the shipped milestone is marked with its date and the next one
is re-planned against what was actually learned. Past milestones are not
rewritten to look more accurate than they were — a roadmap whose history has
been tidied is useless as a record of estimation error.
