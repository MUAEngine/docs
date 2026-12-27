<!--
  SPDX-License-Identifier: MIT
  Copyright (c) 2026 Maifee Ul Asad
-->

# ADR-0011: Asset import scope, and no FBX

| Field | Value |
|-------|-------|
| Author | Maifee Ul Asad |
| Status | Accepted |
| Date | 2026-12-27 |
| Amends | — |
| Superseded by | — |

## Context

The engine is **programming-first**
([procedural generation](../analysis/09-procedural-generation.md)): geometry is
a pure function of a seed, and that is the path the core is built around.

That commitment was read, in the first implementation, as "no importer at
all". The engine could generate a torus from mathematics and could not open a
torus somebody had modelled. That is not what programming-first means. A
terrain generator still needs a rock to scatter, and nobody writes a rock as a
vertex list. Procedural generation decides *how scenes are composed*; it does
not claim that every polygon in them was derived from a formula.

So the question is not whether to import, but **what to import, and where the
importer lives.**

## Decision

### Import is a separate repository, outside the core

[`assets`](https://github.com/MUAEngine/assets) — the same reasoning as
physics. File formats are somebody else's decisions, changing on somebody
else's schedule. The core knows about `Mesh`: positions, normals, UVs,
indices, and a material index. It does not know what an OBJ file is, and when
the next format arrives it still will not need to.

`Mesh` is defined to match the RHI's vertex layout, so conversion to a draw
call is nearly a memcpy. That is the whole interface between the two halves.

### Format scope

| Format | Status | Reasoning |
|--------|--------|-----------|
| OBJ + MTL | **shipped** | Universal, text, specifiable in a day, and every tool exports it. The right first format precisely because it is unambitious. |
| glTF 2.0 | planned | The modern interchange format: nodes, PBR materials, skinning, animation. Designed for runtime loading rather than for a DCC tool's save button. |
| FBX | **excluded** | See below. |
| USD | not planned | Scene interchange for film pipelines. Enormous, and solving a problem this engine does not have. |
| Engine-native binary | planned, later | A preprocessed form of the above, mmap-able, no parsing at load. Only worth building once there is something to preprocess. |

### Why FBX is excluded

FBX is a proprietary Autodesk format with **no published specification**:

1. The binary layout is undocumented and has changed across versions. Every
   open-source reader is reverse-engineered, and each one breaks on files from
   a newer exporter. Carrying one means maintaining a parser that fails
   whenever Autodesk changes something, on their schedule, for files users
   will nonetheless expect to work.
2. Autodesk's own FBX SDK is a **closed-source binary** whose licence is
   incompatible with MIT. It cannot be a dependency of this engine
   ([ADR-0002](0002-rust-first-core-with-c-abi.md)'s licensing posture), and
   shipping it would make the engine's licence a lie.
3. The industry is already migrating to glTF for interchange. Blender, Maya,
   3ds Max, Houdini and Unity all export it, and it was designed for exactly
   this handoff.

The practical answer for a user holding an FBX file is **export to glTF or
OBJ**, which their tool already does. The engine documents that rather than
pretending to support a format it cannot support correctly.

This is a licensing and correctness decision, not a difficulty one. If
Autodesk publishes a specification under compatible terms, it is worth
reopening.

### Import rules

1. **Errors name their line.** A parser that says "parse failed" and nothing
   else makes a 200,000-line file unusable. Every parse error carries a
   location, and messages explain the things about the format that actually
   surprise people — OBJ's 1-based and negative indices, for instance.
2. **Imported data is validated before it reaches the GPU.** The file came
   from somebody else; index ranges, attribute array lengths, finiteness and
   normal length are checked on every import, not on request.
3. **Missing attributes are derived, not faked.** Absent normals are generated
   area-weighted and accumulated across UV seams. A seam splits one surface
   point into two vertices, and treating them separately creases a surface that
   is actually smooth.
4. **A missing material library is not fatal.** Models routinely arrive without
   one. The geometry is the part worth having; the affected meshes get no
   material and the import succeeds.
5. **One mesh, one material.** A material change partway through geometry
   splits the mesh at import time, because a draw call has one material. The
   renderer never has to think about it.
6. **No `unsafe` in a parser.** `unsafe_code = "forbid"` at the workspace root.
   Parsing untrusted files is exactly where it must not appear.
7. **Unknown statements are skipped, not rejected.** They describe features
   this engine does not render; a file containing one is otherwise usable.

### What import deliberately does not do

- **No image decoding.** A material carries a texture *path*. Decoding is a
  separate concern and the renderer has no texture path yet.
- **No scene graph.** OBJ has no transforms, so there is nothing to build one
  from. glTF does, and will require `Scene` to grow nodes — a change to make
  then, with the format that needs it, rather than speculatively now.

## Alternatives considered

| Alternative | Why rejected |
|-------------|--------------|
| No importer; procedural only | Confuses programming-first with programming-only. Real projects need modelled props, and the engine was unusable for them. |
| Import inside the core | Welds somebody else's file formats into the layer that must stay stable. Same mistake as welding in physics. |
| Depend on `assimp` | C++ library covering ~40 formats, including FBX by reverse engineering. Large, a build-system burden across platforms, and inherits the maintenance problem rather than solving it. Its breadth is mostly formats this engine will never need. |
| glTF first, OBJ never | glTF is the better format and the larger job: JSON plus binary buffers plus a material model plus skinning. OBJ in a day proves the whole import-to-draw path, and that path is what glTF then reuses. |
| Vendor the Autodesk FBX SDK | Licence incompatible with MIT. Not available to us at any effort level. |
| Reverse-engineer FBX ourselves | A permanent maintenance liability against an undocumented moving target, for a format the industry is leaving. |

## Consequences

### Positive
- The engine can open files people already have, which is the difference
  between a demo and something usable.
- The import boundary is narrow — one `Mesh` type — so adding glTF touches no
  engine code.
- Validation at the boundary means malformed input produces a diagnosis
  instead of a GPU hang or a blank frame.
- `samples/obj_viewer` renders an imported mesh through the same validated RHI
  path the procedural samples use, so the claim is demonstrated, not asserted.

### Negative
- **A format this engine will not read, that users will ask for.** FBX refusal
  is correct and will still be a recurring support answer. Mitigated by
  documenting the export route prominently.
- Another repository to version and keep compatible with `core`.
- OBJ carries no transforms, units or animation, so early import is limited to
  static props regardless of how good the parser is.

### Neutral
- Procedural generation remains the primary path and the default in samples.
  Import is an option, not a replacement.

## Revisiting

Reopen the FBX decision if Autodesk publishes a specification under terms
compatible with MIT. Reopen the scope list when skinned or animated meshes are
needed — that is glTF's milestone, not OBJ's.
