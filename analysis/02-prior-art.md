<!--
  SPDX-License-Identifier: MIT
  Copyright (c) 2026 Maifee Ul Asad
-->

# Prior art

| Field | Value |
|-------|-------|
| Author | Maifee Ul Asad |
| Status | Accepted |
| Date | 2026-12-27 |
| License | MIT |

This is the summary. Per-project teardowns, with file-level citations, live in
[`MUAEngine/study`](https://github.com/MUAEngine/study).

All projects referenced here are the work of their own authors, under their own
licenses. We cite them as sources of ideas. We do not vendor their code, and no
MUA Engine source file is derived from them unless that file says so explicitly
and carries the upstream notice.

---

## Projects surveyed

Selected from a larger set of forks on relevance to a cross-platform engine.
Projects in the original list that are unrelated to engines, graphics, or GPU
runtimes — web tooling, Android UI catalogues, scrapers, screen recorders,
design systems — were excluded and are listed in
[`study/EXCLUDED.md`](https://github.com/MUAEngine/study/blob/main/EXCLUDED.md)
with the reason.

| Project | Upstream | License | Why it matters to us |
|---------|----------|---------|----------------------|
| ezEngine | [ezEngine/ezEngine](https://github.com/ezEngine/ezEngine) | MIT | The closest reference for a well-structured open C++ engine |
| Flax Engine | [FlaxEngine/FlaxEngine](https://github.com/FlaxEngine/FlaxEngine) | custom (source-available) | Native core plus managed scripting, multi-platform build tooling |
| ash-engine | [afterthat97/ash-engine](https://github.com/afterthat97/ash-engine) | MIT | Minimal, readable OpenGL + Qt renderer — a legible scale model |
| FluidX3D | [ProjectPhysX/FluidX3D](https://github.com/ProjectPhysX/FluidX3D) | custom (non-commercial) | Extreme GPU memory-efficiency discipline in a compute kernel |
| Mitsuba 3 | [mitsuba-renderer/mitsuba3](https://github.com/mitsuba-renderer/mitsuba3) | BSD-3-Clause | Retargetable compute; and **how a scene is lowered to a backend-neutral IR** |
| ZLUDA | [vosen/ZLUDA](https://github.com/vosen/ZLUDA) | Apache-2.0 / MIT | How to structure a large Rust + GPU workspace with a C ABI |
| Nuklear | [Immediate-Mode-UI/Nuklear](https://github.com/Immediate-Mode-UI/Nuklear) | MIT / Unlicense | Zero-dependency immediate-mode UI with a backend-agnostic core |
| Fission | [Fission-Engine](https://github.com/maifeeulasad/Fission) | MIT | A small engine's module and vendor layout |
| SanAndreasUnity | [GTA-ASM/SanAndreasUnity](https://github.com/GTA-ASM/SanAndreasUnity) | MIT | Asset-pipeline reverse engineering against a shipped game |
| PowerInfer | [SJTU-IPADS/PowerInfer](https://github.com/SJTU-IPADS/PowerInfer) | MIT | Hot/cold data partitioning across CPU and GPU |
| DLA-Future | [eth-cscs/DLA-Future](https://github.com/eth-cscs/DLA-Future) | BSD-3-Clause | Task-graph scheduling over heterogeneous compute |
| lc3-vm | [rpendleton/lc3-vm](https://github.com/rpendleton/lc3-vm) | — | A dispatch loop small enough to reason about completely |
| reVC / nfsmw | community decompilations | CC0 / mixed | What shipped-game engine internals actually looked like |

---

## What we are taking

### From ezEngine — module layout and build discipline
`Code/Engine` separates `Foundation`, `Core`, `RendererFoundation`, and then
*per-API* renderer modules (`RendererVulkan`, `RendererDX11`) plus per-API
shader compilers. The renderer abstraction and the renderer implementation are
different modules, and a backend can be absent without the engine failing to
build.

**Adopted:** `render` splits into an RHI crate and one crate per backend, each
independently buildable and each feature-gated. A missing Vulkan SDK degrades
to "that backend is unavailable", never to "the build is broken".

Also adopted: `.clang-format` and `.clang-tidy` checked in at the root and
enforced locally, and `CodingGuidelines.md` as a real document rather than a
README section.

### From ZLUDA — Rust workspace shape at the FFI boundary
ZLUDA separates `cuda_types` (plain type definitions), `cuda_base` (raw
bindings), and the implementation crates, with `default-members` restricting
what a bare `cargo build` compiles.

**Adopted:** `native` exposes `mua-sys` (raw generated bindings, no logic) and
`core` consumes it through a safe wrapper crate. Generated bindings are never
hand-edited and never mixed with logic. `default-members` keeps the common
build fast.

### From Nuklear — a core with no backend opinion
Nuklear's core emits draw commands into a vertex buffer and knows nothing about
the GPU; each backend is an example, not a dependency. One header, no build
system imposed on the consumer.

**Adopted:** `gui` produces a draw-command list that `render` consumes. The UI
layer links no graphics API. This is also the model for how `core` talks to
`render` — command submission, not direct device calls.

### From Mitsuba 3 — retargetable compute
Mitsuba compiles one source description to CPU, CUDA and LLVM backends via a
just-in-time layer, so numerical code is written once.

**Adopted:** the compute abstraction in `core` is written against an abstract
device. CUDA is the reference backend; a portable backend must exist for every
kernel so that no feature is CUDA-only. A kernel without a portable fallback
does not merge.

### From Mitsuba 3 — a scene is *lowered*, not walked
Read again at source level on 2026-12-28, at two commits four years apart. Both
major architectural changes in that window were the same change: **a neutral
intermediate layer appeared between the front end and the back ends, once there
was more than one back end.** Their XML reader became a three-stage
parse → transform → instantiate pipeline; their acceleration-structure building
became a `SceneIR` that Embree, Metal, OptiX and the native builder all consume
without any of them touching the scene graph.

**Adopted, as the shape of the scene work:**

1. The scene owns a **transform hierarchy**; a per-frame lowering pass produces
   **flat draw items**; the renderer sees only the latter. Mitsuba's scene has
   no hierarchy at all — flat vectors by category, one transform per shape,
   reuse through instancing — which a game engine cannot copy, but which says
   precisely where hierarchy belongs: it is an authoring and animation
   structure.
2. The scene format loads as **parse → transform → instantiate**, with the
   intermediate form able to be **written back out**. That round trip is an
   editor's save path, and it is far cheaper to design in than to retrofit onto
   a loader that only loads.
3. A **flattened, dotted-key parameter view** with dirty propagation that
   notifies children before parents. That is a property inspector and an undo
   model at once.

**Consequence already identified:** `mua-assets` flattens glTF node hierarchies
at *import*, which destroys exactly what animation needs. The flattening belongs
in the lowering pass, per frame — a timing mistake rather than a design one, and
cheaper to fix before a scene depends on it.

Full notes: [study/teardowns/mitsuba3.md](https://github.com/MUAEngine/study/blob/main/teardowns/mitsuba3.md).

### From FluidX3D — memory-efficiency as a design constraint
FluidX3D achieves its performance mainly by being ruthless about bytes per
cell, not by clever scheduling. Its build is a 6-line shell script.

**Adopted:** every hot data structure documents its size in bytes and its
access pattern, and that figure is asserted in a test. Also adopted culturally:
the simplest build that works beats the most configurable one.

### From DLA-Future and PowerInfer — scheduling and placement
DLA-Future expresses work as a task graph over heterogeneous resources.
PowerInfer splits data by access frequency across CPU and GPU.

**Adopted:** the frame is a dependency graph of jobs, not a fixed sequence of
phases. Resource placement (which memory a buffer lives in) is a property of
the data, declared once, not a decision re-made at each call site.

### From Flax and ash-engine — the editor relationship
Flax builds the editor as a first-class consumer of the engine with its own
packaging scripts per platform. ash-engine stays legible precisely because it
does not have an editor.

**Adopted:** the editor is a *sample application* that uses only public API.
If the editor needs something the public API cannot express, the API is wrong.
This keeps ash-engine's legibility while leaving Flax's path open.

---

## What we are explicitly not taking

| Pattern | Seen in | Why we decline it |
|---------|---------|-------------------|
| Per-platform generator scripts (`GenerateProjectFiles.bat`/`.sh`/`.command`) | Flax, ezEngine | Three scripts that drift. One `Makefile` with platform detection instead. |
| Deep inheritance in the scene graph | most C++ engines | Cache-hostile on hot paths. See [ADR-0006](../adr/0006-ecs-core-with-oop-seams.md). |
| Hungarian-style type prefixes (`ez`, `Flax`) | ezEngine, Flax | Rust modules and C++ namespaces already scope names. The C ABI uses a `mua_` prefix because C has no namespaces — that is the only place it is justified. |
| Git submodules for every dependency | Flax, Mitsuba, Nuklear, Fission | A clone that needs `--recursive` to build is a clone that fails. Dependencies are fetched by the build, pinned by lockfile. |
| Engine-owned `main()` and project format | Flax (`.flaxproj`), Unity | Conflicts with goal G4, embeddability. |
| A single monolithic header | Nuklear (`nuklear.h`) | Brilliant for distribution, hostile to incremental compilation at engine scale. We take the *decoupling*, not the packaging. |
| Non-commercial or source-available licensing | FluidX3D, Flax | MUA Engine is MIT. We read these for ideas only — no code, no assets. |

---

## Honest assessment of what the survey did not settle

- **Physics.** None of the surveyed projects gives a usable answer for a
  permissively licensed, GPU-friendly physics core. Open question in the
  [risk register](07-risk-register.md) (R4).
- **Audio.** Nothing in the survey touches audio at all. Unaddressed.
- **Asset streaming at scale.** SanAndreasUnity shows the reverse-engineering
  side but runs on Unity's streaming, so the hard part is not demonstrated.
- **Shader authoring.** ezEngine ships three shader compilers. We have not yet
  chosen between a single source language cross-compiled per backend, and
  per-backend sources. Deferred to an ADR under `render`.
