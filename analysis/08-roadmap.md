<!--
  SPDX-License-Identifier: MIT
  Copyright (c) 2026 Maifee Ul Asad
-->

# Roadmap

| Field | Value |
|-------|-------|
| Author | Maifee Ul Asad |
| Status | Living document |
| Date | 2026-12-29 |
| License | MIT |

Milestones are named by their target release, which is a calendar version
(`YYYY.MM.PATCH` — see [versioning](../process/versioning.md)). **Releases ship
on the calendar; scope is what moves.** A feature that is not ready is cut from
the release, never the other way round.

Every milestone must end in something a person can run. A milestone that
delivers only infrastructure has failed, regardless of how much infrastructure
it delivered (risk R1).

Checkbox legend: `[x]` done, `[ ]` not started, **`[~]` partly done** — with the
part that is missing named, because "in progress" on its own tells a reader
nothing they can act on.

---

## Where the project actually is · 2026-12-29

Measured by running the gates, not estimated.

| | |
|---|---|
| Repositories | 18 — 16 public, 2 private |
| Rust | ~47,000 lines, tests included |
| C / C++ / CUDA | ~630 lines |
| Tests | **1,150 passing, 0 failing, 0 ignored** |
| Runs today | `spin`, `triangle`, `terrain` (CPU **and** GL), `window` (GL, on screen), `obj_viewer`, `gltf_viewer`, `sprites`, `articulated`, and the editor |
| Graphics backends | `null`, `cpu`, `gl` on screen · `vulkan` offscreen, no swapchain · `metal`, `d3d12` stubs |
| Blocking the next milestone | nothing named; picking and the translate gizmo landed 2026-12-28 |
| Blocking `2027.09` | no Mac, no Windows machine |

The honest summary of the first fortnight: **most of `2027.03` and half of
`2027.06` arrived early, and two things that were listed as unscheduled
(physics, audio) exist** — while two items from `2027.01` are still open. The
plan was wrong in both directions at once, which is the normal case and the
reason this document records dates rather than hiding them.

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

- [x] `build`: Makefile orchestration, Linux toolchain file, `make doctor`
- [x] `core`: arena allocator, math, generational handle table
- [x] `core`: archetype ECS — spawn, despawn, query, swap-remove
- [x] `core`: job pool with parallel-for *(not yet work-stealing — see below)*
- [x] `core`: `mua-procgen` — deterministic noise, PRNG, mesh generation
- [x] `render`: `mua-rhi` traits, `null` backend, **and a software rasterizer**
- [x] `samples`: `spin`, `triangle`, `terrain` — all self-verifying
- [x] `native`: Linux platform shim — X11 window and events (`mua-platform`)
- [ ] `core`: deferred structural change via command buffers
- [ ] `core`: work-stealing scheduler with dependency edges

**Runnable artifact:** `make run-spin` prints a frame-time histogram for
100,000 entities. No pixels yet, deliberately — this milestone tests the core,
and adding a GPU would hide which half is slow.

**Exit criterion:** `bench-ecs` and `bench-jobs` produce numbers. They do not
have to be good numbers. They have to exist, so that
[the performance model](06-performance-model.md) stops being a guess.

**Status, 2026-12-27:** the numbers exist, and they are not good — 1 M entities
cost 19.7 ms single-threaded against a 4 ms budget, later 8.89 ms after the ECS
column-clone bug was found. Both against a 4 ms budget, which is not being
relaxed to match. Recorded in the
[performance model](06-performance-model.md#first-measurements--2026-12-27).

Scope delivered ahead of plan: a working software rasterizer, procedural
generation, and the platform shim. Scope still behind plan: command buffers and
the work-stealing scheduler — both deferred deliberately, because nothing has
yet needed them enough to justify designing them around a guess.

---

## `2027.03` — First triangle

- [~] `render`: Vulkan backend — device, pipeline, command recording ✅; **swapchain not written**
- [x] `render`: texture sampling on the GPU, checked against the oracle
- [x] `render`: `mua-sprite` — 2D batching, bitmap text, frame animation
- [x] `app`: `mua-app` — window, input, fixed timestep, rendering and audio in one loop
- [x] `audio`: device output (ALSA), so the mixer reaches a speaker
- [~] `render`: frame graph — declare, compile, execute ✅; barriers are conservative, not yet derived from pass declarations
- [~] `core`: shader compilation to SPIR-V ✅ (`naga`, at build time); **no on-disk artifact cache**
- [x] `gui`: immediate-mode core emitting backend-agnostic draw commands
- [x] `core`: profiler with chrome-trace export (`mua-profile`) — plus counters and frame percentiles
- [~] `samples`: `triangle` ✅, `window` ✅ (not planned); `cubes` — 50,000 instanced draws, not written

**Runnable artifact:** a window with geometry in it, a debug overlay, and a
profiler trace you can open.

**Exit criterion:** the frame graph has survived a real barrier bug. If nothing
broke, the sample was too simple.

**Status, 2026-12-27:** most of this landed three months early, and the exit
criterion is **met** — integration found three ordering bugs that no unit test
had: a valid `Write`→`ReadWrite` chain rejected as a cycle, a writer chain
ordered by declaration rather than production, and readers pointed at the last
writer instead of their own. The sample was not too simple.

What is genuinely left here is the swapchain, the profiler, and `cubes`.
Rendering is validated **offscreen against the CPU oracle** on both GL and
Vulkan (Vulkan to 0.00/255), and the `window` sample presents through GL — so
the missing swapchain blocks Vulkan presentation specifically, not "a window
with geometry in it".

---

## `2027.06` — Compute and assets

- [x] `core`: compute device abstraction with a CPU reference backend
- [x] `native`: CUDA reference backend, optional, parity-checked against the CPU one
- [x] `core`: asset system — load, refcount, hot-reload, dependency resolution (`mua-asset`)
- [x] `core`: virtual filesystem with mountable sources (`mua-vfs`) — *archives not yet*
- [~] `tools`: asset compiler for glTF 2.0 and KTX2 — **glTF is read at runtime**; no compiler, no KTX2
- [ ] `samples`: `particles` — 10 M GPU particles on both compute backends
- [x] `assets`: import — OBJ, MTL, glTF 2.0 and PNG ([ADR-0011](../adr/0011-asset-import-scope.md), [ADR-0012](../adr/0012-asset-system-and-textures.md)), *not planned here*
- [x] `render`: texture sampling in the RHI — *CPU backend only; GL and Vulkan advertise none*

**Runnable artifact:** a particle demo that runs identically with and without
CUDA present, and reports which backend it chose and why.

**Exit criterion:** invariant I4 has been tested, not merely asserted — the
same kernel produces the same result on both backends.

**Status, 2026-12-27:** both halves are now done, three months early, and
`samples/gltf_viewer` is the proof: a file on disk becomes a textured frame
through the VFS, the asset store, the glTF parser, the PNG decoder and the RHI,
and the sample verifies that the **texture reached the frame** rather than that
it exited zero.

I4 is tested — CUDA kernels are checked against the CPU implementation rather
than trusted.

What the first integration found is worth recording: `gltf::load` could read
buffers only from the filesystem, so a `.glb` loaded through the VFS and a
`.gltf` with an external `.bin` beside it did not. Neither crate was wrong on
its own; the seam between them had no door in it, and no test on either side
could have found it. That is the argument for this kind of sample, made
concrete.

Still missing here: an offline asset compiler, KTX2, archive mounts, and the
particles sample. Textures sample on the CPU backend only — GL and Vulkan
advertise that they cannot, which is the next piece of work in `render`.

---

## `2027.09` — Cross-platform

- [~] `native`: Windows platform shim; `render`: D3D12 backend — **stub only**, every call returns `Unsupported`
- [~] `native`: macOS platform shim; `render`: Metal backend — **stub only**
- [ ] `build`: cross-compilation toolchain files for all tier-1 targets
- [x] `extensions`: extension SDK with ABI version handshake, *landed 2026-12*
- [ ] `docs`: embedding guide for foreign-language hosts
- [ ] `samples`: every prior sample passing on all three tier-1 platforms

**Runnable artifact:** the same sample binary set, built and verified on Linux,
Windows and macOS.

**Exit criterion:** tier-1 means tier-1 per [goal G3](01-goals-and-non-goals.md)
— the full suite passes on each, verified locally before the tag.

**Status, 2026-12-27:** the Metal and D3D12 stubs exist so the backend matrix
compiles and ranks on every platform, and each unimplemented call carries a
`TODO` naming what it needs. They render nothing and say so. This milestone is
**blocked on hardware, not on design**: there is no Mac and no Windows machine
here, and the exit criterion says *verified*, not *assumed*.

---

## `2027.12` — Usable

- [ ] `render`: PBR forward+ with clustered light culling
- [~] `core`: scene serialization — **text (JSON) done**, binary not written
- [ ] `core`: reflection sufficient for editor inspection
- [x] `gui`: inspector and scene debugger built strictly on public API — *arrived 2026-12, as `editor`*
- [ ] `docs`: complete API reference and a getting-started tutorial
- [ ] `samples`: a small but complete playable sample game

**Runnable artifact:** a game. Small, but finished.

**Exit criterion:** someone who is not the author clones the repository and
reaches a running sample in under ten minutes, measured
(NFR-01). Until that has actually been observed on someone else's machine,
goal G2 is unproven.

---

## What is being built right now · 2026-12-28

Not a milestone — a run of work aimed squarely at *being able to make a game*,
after a gap analysis against four real titles (Virtua Cop 2, Beach Head, and two
of the author's own earlier projects).

| | |
|---|---|
| `Mat4::inverse` and `ray_through_pixel` | ✅ the light-gun primitive |
| `mua-profile` | ✅ scopes, counters, percentiles, Chrome trace |
| GPU texture sampling | ✅ GL, oracle-checked, with `Nearest` for pixel art |
| `mua-sprite` | ✅ batching, a built-in 5×7 font, frame animation |
| Audio device output | ✅ ALSA through `dlopen`, silent fallback |
| `mua-app` | ✅ one loop: window, input, fixed timestep, render, audio |
| Scene representation | ✅ `mua-scene`: hierarchy, lowering, import |
| Billboards | ✅ spherical and cylindrical, sorted |
| Instancing | **not yet justified** — the profiler says lowering is 0.9% of a frame and draw-call cost needs a GPU measurement we have no content for |
| Scene file format | ✅ parse → transform → instantiate, with write-back |
| The editor | ✅ outliner, inspector, viewport, save and load |
| A 3D viewport, undo, and model loading | ✅ orbit camera, 64 document snapshots, models through a sandboxed VFS |
| Picking and gizmos | ✅ ray against the drawn triangles, and a translate handle that is geometry like any other |
| Materials, particles, animation, audio decoding | ✅ the four gaps the [game gap analysis](10-game-gap.md) named, closed 2026-12-28/29 |
| Skinning | ✅ CPU, per ADR-0014; GPU skinning waits for a measurement |
| Ogg container | ✅ CRC-checked, packets reassembled; the Vorbis codec is not written |
| **Rotate and scale handles, and the Vorbis codec** | **next** |

The analysis that set this order is worth keeping: a 2D game like the author's
*Slicer 2D* was about three weeks away and most of that distance has now been
covered; Virtua Cop 2 and Beach Head need particles and animated characters on
top; and a night-driving open world needs shadows, post-processing and vehicle
physics, which is months rather than weeks.

---

## Beyond

Not scheduled, listed so the omissions are deliberate rather than forgotten:
animation, networking (N8), Android and WebAssembly (FR-44), a full scene
editor (N5), scripting bindings (N3), console backends (N2).

**Physics and audio were on this list and are no longer**, which is an
estimation error worth recording rather than quietly deleting. Both now exist —
`physics` (collision, rigid bodies, friction, contact-island sleeping) and
`audio` (a real-time-safe mixer) — built outside any milestone because the
abstractions above them needed something real to carry. R4's mitigation is
unchanged and is the reason both sit **outside the core**: the choice can still
be swapped for Rapier or Jolt without touching the engine.

Physics has **angular dynamics** as of 2026-12-27: contacts carry a point,
impulses produce torque, and spheres roll. A rotated box still *collides* as its
axis-aligned extent, and box-box contacts are a single point rather than a
manifold, so a stack of crates rocks where a stack of spheres does not. Both are
recorded in that repository rather than scheduled here.

---

## How this document changes

At each release, the shipped milestone is marked with its date and the next one
is re-planned against what was actually learned. Past milestones are not
rewritten to look more accurate than they were — a roadmap whose history has
been tidied is useless as a record of estimation error.
