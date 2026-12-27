<!--
  SPDX-License-Identifier: MIT
  Copyright (c) 2026 Maifee Ul Asad
-->

# Executive summary

| Field | Value |
|-------|-------|
| Author | Maifee Ul Asad |
| Status | Accepted |
| Date | 2026-12-27 |
| License | MIT |

---

## What we are building

**MUA Engine** is a cross-platform game engine whose runtime core is written in
Rust, whose hardware-facing and compute-heavy layers are written in C, C++ and
CUDA, and whose builds are orchestrated by Make. It targets Linux, Windows and
macOS first, with Android and WebAssembly as planned second-wave targets.

The engine is distributed as a **library with a stable C ABI**, not as an
application framework you must live inside. A game embeds MUA Engine; MUA
Engine does not own your `main()`.

## Why another engine

Honest framing: the world does not need another Unity. It does, however, have
real gaps that a small, disciplined project can fill, and those gaps are what
we aim at.

1. **Builds that just work.** A clean checkout plus `make` produces a running
   engine with no account, no launcher, no cloud credits and no network beyond
   dependency fetch. Most engines fail this.
2. **Embeddability over framework capture.** A stable C ABI means the engine is
   usable from Rust, C++, C#, Python, Zig or anything with an FFI, and usable
   *inside* a host application rather than only as one.
3. **GPU compute as a first-class subsystem.** Physics, fluids, particles and
   culling are designed against a compute abstraction from day one, with CUDA
   as the reference high-performance backend. In most engines compute is a
   late bolt-on.
4. **Documentation and decisions as artifacts.** Every structural decision has
   an ADR. Nothing structural changes without a written record of why.

## Shape of the system

```
                      ┌───────────────────────────────┐
   your game  ────────▶   mua_abi  (stable C ABI)      │
   (any lang)          └───────────────┬───────────────┘
                                       │
                      ┌────────────────▼───────────────┐
                      │  core   — ECS, scheduler,      │
                      │           math, memory, time,  │
                      │           assets, platform     │   Rust
                      └───┬────────────┬───────────┬───┘
                          │            │           │
              ┌───────────▼──┐  ┌──────▼─────┐  ┌──▼──────────┐
              │   render     │  │ extensions │  │    gui      │   Rust
              │  RHI + GPU   │  │  plugin    │  │ editor + UI │
              │  backends    │  │   SDK      │  └─────────────┘
              └───────┬──────┘  └────────────┘
                      │
              ┌───────▼───────────────────────────────┐
              │  native — platform shims, CUDA        │   C / C++ / CUDA
              │           kernels, vendor SDK glue    │
              └───────────────────────────────────────┘
```

## Core technical bets

| Bet | Choice | ADR |
|-----|--------|-----|
| Core language | Rust, with a stable C ABI boundary | [0002](../adr/0002-rust-first-core-with-c-abi.md) |
| Repository layout | Polyrepo under one organization | [0003](../adr/0003-polyrepo-layout.md) |
| Versioning | Date-based CalVer `YYYY.MM.PATCH` | [0004](../adr/0004-calver-release-scheme.md) |
| CI | Local, Make-driven; no hosted runners | [0005](../adr/0005-no-github-actions-local-ci.md) |
| Data model | Data-oriented ECS with object-oriented seams | [0006](../adr/0006-ecs-core-with-oop-seams.md) |
| Graphics | Own RHI over Vulkan / Metal / D3D12 | [0007](../adr/0007-rhi-and-backend-selection.md) |
| Secrets | Encrypted at rest, never in a public repo | [0008](../adr/0008-secrets-handling.md) |

## The one tension worth naming up front

The project brief asks for **object-oriented design** and for **state-of-the-art
performance**. In 2026 these pull in opposite directions at the data layer: the
state of the art for engine hot paths is data-oriented design — structure-of-arrays
layouts, archetype storage, cache-friendly linear iteration — which is the
antithesis of an inheritance hierarchy of fat objects.

We resolve this rather than pretend it away:

- **Hot paths are data-oriented.** Transforms, physics bodies, renderables and
  particles live in packed columnar storage and are processed in bulk.
- **Seams are object-oriented.** Subsystem boundaries, device abstractions,
  asset loaders, extensions and editor tooling are expressed as interfaces
  (Rust traits, C++ abstract classes) with encapsulated state, polymorphic
  dispatch and clear ownership. This is OOP in the Liskov and Parnas sense —
  encapsulation and substitutability — not in the deep-inheritance sense.

Full reasoning: [ADR-0006](../adr/0006-ecs-core-with-oop-seams.md).

## Current status

Scaffold. The repository structure, standards and decision records exist. The
runtime does not yet. See the [roadmap](08-roadmap.md) for sequencing and the
[risk register](07-risk-register.md) for what is most likely to go wrong.
