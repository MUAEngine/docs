<!--
  SPDX-License-Identifier: MIT
  Copyright (c) 2026 Maifee Ul Asad
-->

# ADR-0014: Skinning happens on the CPU, for now

| Field | Value |
|-------|-------|
| Author | Maifee Ul Asad |
| Status | Accepted |
| Date | 2026-12-29 |
| Amends | — |
| Superseded by | — |

## Context

[The gap analysis](../analysis/10-game-gap.md) named animation as the third of
four gaps and split it in two. The rigid half landed: glTF channels import, and
a `Player` applies a clip to the hierarchy, so a segmented character — the kind
a 1990s arcade game used — animates correctly.

Skinning is the other half, and the question it asks is not "should we" but
**where the deformation runs**, because that answer changes the vertex format
every draw in the engine shares.

`mua_rhi::Vertex` is 36 bytes and pinned by a test that calls the size "part of
the contract between the engine and every backend". Four joint indices and four
weights add 24 bytes to it — a 67% increase — and they would be carried by HUD
quads, sprites, particles, terrain and every other vertex that will never be
skinned.

## Decision

### Skinning deforms vertices on the CPU, into the existing format

A skinned mesh is deformed once per frame into an ordinary vertex buffer. Every
backend draws it, including the software rasterizer, and nothing about the
vertex layout changes.

### Why not the vertex shader, which is where skinning usually goes

Three options were real:

| | Cost |
|---|---|
| **Widen `Vertex`** | 24 bytes on every vertex in the engine, almost all of which have no skin. The sprite batch would pay for the characters. |
| **A second vertex format and pipeline** | The honest GPU answer, and a second path through the RHI, the shader cache and all four backends — including the oracle, which must implement it or stop being able to check it. |
| **Deform on the CPU** | Cost per skinned vertex per frame, paid only by meshes that are skinned. |

The third is chosen for the same reason instancing was refused: **nothing has
measured a problem yet**, and the engine already deforms vertices on the CPU in
two places that have been measured and found cheap — the editor rebuilds its
whole viewport buffer every frame, and `MaterialBatch` transforms every vertex
it gathers.

The arithmetic that matters: an arcade-era character is one to three thousand
vertices. Twenty of them is sixty thousand vertex transforms a frame, which is
the same order as the terrain sample already does per frame on one core.

### What would reverse this

A measurement, not an opinion. When the profiler shows skinning taking a
material share of a frame at the content a real game has, the second vertex
format becomes worth its cost and this ADR gets superseded. The interface is
chosen so that reversal is local: a caller asks for a deformed buffer and does
not know whether a CPU loop or a vertex shader produced it.

### The palette is computed from the live hierarchy, not stored

A skin's joint matrices are `world_matrix(joint) * inverse_bind_matrix`, derived
each frame from the scene the animation already drives. Nothing caches a pose,
because a cached pose is a second source of truth for where a character is, and
the first one — the hierarchy — is the one an editor edits and a clip animates.

## Consequences

- Skinned characters work on every backend, today, including the CPU oracle, so
  the parity tests cover them like anything else.
- Memory: one deformed vertex buffer per skinned mesh instance, reused across
  frames rather than reallocated.
- A skinned mesh cannot share its vertex buffer between two instances in
  different poses, because the buffer *is* the pose. That is inherent to CPU
  skinning and is the cost being accepted.
- Joints and weights still have to be **imported** and kept, so moving to a
  vertex shader later is a change to where the loop runs rather than a change
  to what the importer reads.
