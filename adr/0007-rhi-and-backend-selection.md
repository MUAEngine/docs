<!--
  SPDX-License-Identifier: MIT
  Copyright (c) 2026 Maifee Ul Asad
-->

# ADR-0007: Own RHI abstraction over native graphics APIs

| Field | Value |
|-------|-------|
| Author | Maifee Ul Asad |
| Status | Accepted |
| Date | 2026-12-27 |
| Supersedes | — |
| Superseded by | — |

> **Amended by [ADR-0010](0010-configurable-backend-matrix.md).** The rejection
> of OpenGL below is superseded; GL is now a supported compatibility and
> bring-up backend, and OpenCL joins CUDA for portable compute. Everything else
> here — own RHI, abstract up not down, `wgpu` declined — stands.

## Context

Three tier-1 platforms (G3) means three graphics APIs: Vulkan on Linux, D3D12
on Windows, Metal on macOS. MoltenVK can put Vulkan on macOS, but it is a
translation layer with its own performance characteristics and its own bugs,
and on Windows D3D12 is simply better supported than Vulkan by drivers and
tooling.

So something must abstract over them. The question is whether we write it or
adopt one, and how thick it should be.

Requirements that bear on this: FR-20 (explicit resource lifetimes), FR-21
(multi-threaded command recording), FR-22 (frame-graph barrier tracking),
FR-23 (bindless where available), FR-30 (compute sharing the same device
abstraction), and NFR-12 (core links headless).

## Decision

**MUA Engine implements its own RHI**, `mua-rhi`, as a thin abstraction that
sits *close to* the native APIs rather than hiding them.

Structure (the ezEngine pattern, adopted explicitly):

- `mua-rhi` — traits and types only. No backend dependency, no linkage to any
  graphics library.
- `mua-rhi-vulkan`, `mua-rhi-metal`, `mua-rhi-d3d12` — one crate per backend,
  each feature-gated and each independently absent.
- `mua-rhi-null` — a no-op backend so core and tooling are testable headless.

Design position: **abstract up, not down.** The RHI exposes explicit resource
lifetimes, explicit synchronization points, command buffers recorded from
multiple threads, and descriptor/binding models — because emulating a modern
explicit API on top of an OpenGL-shaped abstraction loses far more than
abstracting upward from the explicit ones. The cost is verbosity, paid at L3;
convenience is provided by helpers at L4, never by weakening L3.

Backend selection is at runtime, from a ranked candidate list, with the chosen
backend and the reason logged.

Sequencing, to control risk R3: **Vulkan only through `2027.03`.** Metal and
D3D12 begin at `2027.09`, after the RHI has been loaded by real work and is
unlikely to churn. Writing three backends against an unproven abstraction would
mean rewriting three backends.

Shader strategy is explicitly **not decided here**; it gets its own ADR in
`render` once there is a renderer. The options (one source language
cross-compiled per backend, versus per-backend sources) have different costs
that are not yet legible.

## Alternatives considered

### `wgpu`
Mature, cross-platform, well maintained, covers all three backends plus
WebGPU, and is the obvious pragmatic choice for a Rust engine. Adopting it
would remove most of risk R3 outright.

Rejected, with real reluctance. Reasons, in order of weight:

1. **It targets the WebGPU specification**, which is a safety-and-portability
   least-common-denominator. Features central to this project's performance
   story — full bindless, device-generated commands, fine-grained explicit
   barriers — are either absent, late, or unavailable because WebGPU cannot
   express them.
2. **The frame graph needs barrier-level control** (FR-22). `wgpu` performs its
   own resource state tracking, so the engine would be tracking state on top of
   a layer that is already tracking state — the layering fights the design.
3. **CUDA interop** (FR-30) requires reaching native device handles, which an
   abstraction designed to hide them makes awkward.

Counterargument, stated fairly: `wgpu` would almost certainly get the engine to
a working renderer *much* faster, and risk R1 (scope) is scored higher than R3
(backends). A reasonable person could decide the other way. If the Vulkan
backend proves to be a sink, this is the decision to reopen first.

### Vulkan everywhere via MoltenVK
One backend, three platforms. Rejected: a translation layer's performance and
bug surface on macOS, worse driver and tooling support on Windows than D3D12,
and it forfeits the native-API access that FR-30 and FR-23 need.

### OpenGL / OpenGL ES as a baseline
Rejected: deprecated on macOS, no multi-threaded command recording (FR-21),
no modern binding model, and compute support is poor. It would cap the engine
below its stated goals from day one.

### `ash` (raw Vulkan bindings) with no abstraction at all
Rejected: it is not an abstraction, so it answers nothing — Metal and D3D12
would still need somewhere to live. `ash` is, however, what
`mua-rhi-vulkan` is built on.

## Consequences

### Positive
- Full access to native API features; nothing is capped by a portability
  specification.
- The frame graph owns resource state exclusively, which is what makes
  automatic barriers coherent rather than doubled.
- CUDA interop is reachable because native handles are reachable.
- A backend may be absent without breaking the build — a missing Vulkan SDK
  degrades to "that backend is unavailable" (G2).
- The null backend makes the engine testable without a GPU (NFR-12).

### Negative
- **This is the single largest piece of work in the project.** Three explicit
  graphics APIs, kept at feature parity, maintained indefinitely. It is the
  main contributor to risk R3 and a significant contributor to R1.
- Three descriptor models, three synchronization models, three shader
  bytecode formats to reconcile.
- No WebGPU path, so WebAssembly (FR-44) would need a fourth backend.
- We inherit the bug surface of three drivers instead of borrowing a
  well-tested abstraction's accumulated workarounds.

### Neutral
- The RHI will resemble `wgpu`'s and ezEngine's shapes in places. Convergence,
  not derivation.

## Revisiting

Reopen if, by the `2027.03` milestone, the Vulkan backend has consumed
disproportionate effort relative to the rest of the engine — or at any point
WebAssembly becomes a priority, since that materially strengthens the `wgpu`
case. A superseding ADR would most likely propose `wgpu` behind the `mua-rhi`
traits as an additional backend, which the current structure permits without
redesign.
