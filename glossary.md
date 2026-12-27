<!--
  SPDX-License-Identifier: MIT
  Copyright (c) 2026 Maifee Ul Asad
-->

# Glossary

| Field | Value |
|-------|-------|
| Author | Maifee Ul Asad |
| Status | Living document |
| Date | 2026-12-27 |
| License | MIT |

Terms as **this project** uses them. Several have looser meanings elsewhere;
where that is true, it is noted.

---

| Term | Meaning here |
|------|--------------|
| **ABI** | The binary interface of the C surface (`mua_abi`). Versioned independently of the release version, via `mua_abi_version()`. |
| **ADR** | Architecture decision record. Append-only; superseded, never edited. See [ADR-0001](adr/0001-record-architecture-decisions.md). |
| **Archetype** | The set of component types an entity has. Entities sharing an archetype share a storage table. |
| **Arena** | A bump allocator reset wholesale rather than freed per allocation. The frame loop allocates only from arenas. |
| **Backend** | A concrete implementation of a device seam — `mua-rhi-vulkan`, the CUDA compute backend. Independently absent by design. |
| **Bindless** | A descriptor model where shaders index a large resource table rather than binding per draw. Used where the device supports it; a bound fallback exists. |
| **CalVer** | Calendar versioning, `YYYY.MM.PATCH`. See [ADR-0004](adr/0004-calver-release-scheme.md). |
| **Column** | One component type's contiguous storage within an archetype table. Structure-of-arrays. |
| **Command buffer** | Two distinct uses: (a) GPU commands recorded for submission; (b) deferred ECS structural changes applied at a sync point. Disambiguated in context. |
| **Component** | Plain data attached to an entity. No methods, no vtable, no inheritance. |
| **Compute device** | The seam over CUDA, RHI-compute and CPU execution. Every kernel targets it, never a backend directly. |
| **Data-oriented design** | Organizing data by access pattern rather than by conceptual object. The hot-path discipline of [ADR-0006](adr/0006-ecs-core-with-oop-seams.md). |
| **Deferred structural change** | Adding or removing a component is recorded and applied at a sync point, not immediately — so in-flight iteration is not invalidated. |
| **ECS** | Entity–component–system. Entities are identities, components are data, systems are functions over spans of components. |
| **Entity** | An identity, not an object. A generational handle `(index, generation)` with no data of its own. |
| **Frame graph** | The per-frame dependency graph of passes, resolved in three phases — declare, compile, execute — which is where barriers and transient-memory aliasing are derived. |
| **Generational handle** | `(index, generation)`. Despawning bumps the generation, so a stale handle resolves to `None` instead of reading freed memory. Invariant I3. |
| **Headless** | Running with no graphics device, via the `null` backend. Required by NFR-12. |
| **Hot / cold data** | Fields read every frame versus fields read rarely. Kept in separate components so they never share a cache line. |
| **Invariant (I1–I4)** | The four non-negotiable architectural rules. See [architecture overview](analysis/04-architecture-overview.md). |
| **Job** | A unit of parallel work in the scheduler, declaring its component access so dependencies can be derived. |
| **Mini commit** | One logical change, pushed immediately. The project's working unit. |
| **`native`** | The C/C++/CUDA layer, L0. Exports C only; C++ types never cross its boundary. |
| **OOP seam** | A boundary where implementations are substitutable behind an interface. Where object orientation applies in this project — as opposed to per-entity, where it does not. |
| **Parallel-for** | Splitting a span across workers in chunks. The default shape of a system. |
| **Pass** | A frame-graph node declaring the resources it reads and writes. |
| **RHI** | Render hardware interface. The abstraction over Vulkan, Metal and D3D12. See [ADR-0007](adr/0007-rhi-and-backend-selection.md). |
| **Runtime form** | The compiled, memory-mappable form of an asset, needing no parsing at load. Distinct from the source form (glTF, KTX2). |
| **Seam** | See *OOP seam*. |
| **Stall** | Blocking on the GPU or IO. Named with a `_blocking` suffix and visible as such in profiler traces. |
| **Structure-of-arrays (SoA)** | One array per field. The storage layout for anything iterated in bulk. Opposite: array-of-structures (AoS). |
| **`-sys` crate** | A crate of `bindgen`-generated raw bindings with no logic. Exactly one safe wrapper crate sits above each. |
| **System** | A function over spans of components. Not a class, not an object with `Update()`. |
| **Tier 1** | A platform where the full test suite passes and a maintainer can run it locally. Currently Linux, Windows, macOS. |
| **Transient resource** | A GPU resource living within one frame, whose memory the frame graph may alias with another transient resource. |
| **Work stealing** | The scheduler's load-balancing strategy: idle workers take jobs from busy workers' queues. |
