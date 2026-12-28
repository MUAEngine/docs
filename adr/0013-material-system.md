<!--
  SPDX-License-Identifier: MIT
  Copyright (c) 2026 Maifee Ul Asad
-->

# ADR-0013: Materials, and how a draw gets its texture

| Field | Value |
|-------|-------|
| Author | Maifee Ul Asad |
| Status | Accepted |
| Date | 2026-12-28 |
| Amends | [ADR-0012](0012-asset-system-and-textures.md) |
| Superseded by | — |

## Context

Import already produces materials. `mua_assets::Material` carries a base colour,
specular, metallic, roughness and an index to a base-colour image, and
`Mesh::material` names which one a mesh uses. That half has worked since
ADR-0012.

The renderer throws it away. The RHI binds **one texture per draw**, and the
glTF sample says so in a comment before doing exactly that: it searches the file
for the first base-colour texture and draws the whole model with it. A model
with a body texture and a glass texture renders as one of them.

[The game gap analysis](../analysis/10-game-gap.md) puts this first of four,
because it blocks three of the four games it measures against.

The question this ADR answers is not "should there be materials" — the import
side already decided that. It is **where the GPU-side material lives, what it
is keyed by, and what orders the draws**.

## Decision

### The GPU material is in `mua-render`, and knows nothing about file formats

| Crate | Layer | Knows about |
|-------|-------|-------------|
| `mua-assets` | L2 | OBJ, MTL, glTF, PNG. A material as the **file** describes it |
| `mua-rhi` | L3 | Buffers, textures, draws. No concept of a material |
| `mua-render` | L4 | A material as the **GPU** needs it, and the order to draw them in |

`mua-render` may depend on `mua-assets` — L4 above L2 — and deliberately does
not. A renderer that knows what glTF is has to change when a new format arrives,
and the conversion is a dozen lines the caller writes once. The import crate
describes what a file said; the render crate describes what a draw needs. They
are nearly the same shape today and will not stay that way: a file has a
`shininess`, a GPU wants a bound texture and a constant buffer.

### Materials live in a table and are named by a plain index

`MaterialId(u32)` into a `Materials<D>` table, not a generational handle.

The project uses generational handles for scene nodes, bodies and assets because
those are **removed while references to them survive** — that is the problem a
generation solves. Materials are loaded with a level and dropped with it; there
is no removal path, so a generation would be a field nothing reads and a
comparison nothing fails. When unloading arrives this becomes generational and
the type name does not change, which is the point of it being a newtype.

### The table owns the GPU textures

A material's texture is uploaded once, by the table, and shared by every mesh
that names that material. The alternative — a texture per mesh — re-uploads the
same image for every object that uses it, which is how a scene of fifty crates
becomes fifty copies of one crate texture.

### Draws are grouped by material, and the order is deterministic

The draw list is sorted by `MaterialId` and emitted as one draw per material.
Two consequences, both intended:

- **The number of texture binds follows the material count, not the object
  count.** That is the entire performance argument for materials existing as a
  concept rather than as a field on a mesh.
- **The order is the same every frame**, because it is a sort on a stable key
  rather than hash iteration. [NFR-06](../analysis/03-requirements.md) asks for
  determinism, and a renderer whose draw order wobbles makes every frame-time
  comparison noise.

Transparency will eventually need a *second* ordering — back to front, by
distance, after the opaque pass. That is a sort on a different key over a subset,
not a different system, and it is not written yet.

### The base colour factor is a uniform, not baked into vertices

A material's colour multiplies in the shader, like its texture does. Folding it
into vertex colours at upload would make geometry un-shareable between two
materials that differ only in tint — which is the cheapest material variation
there is and the one a game uses most.

Both the GL backend and the CPU rasterizer carry it, because the rasterizer is
the oracle ([ADR-0010](0010-configurable-backend-matrix.md)) and an oracle that
does not implement a feature cannot check it.

## Consequences

- A model with many materials draws correctly, which is the point.
- `mua-render` gains a dependency-free `Material` that callers map onto. Every
  importer needs a dozen lines of conversion; there is no trait and no
  registration.
- The RHI is unchanged in shape: `DrawCall` does not grow a material field, and
  per-material state arrives through the draw entry point instead. Adding a
  field would have broken every struct literal in every repository for a value
  most draws do not set.
- Normal maps, roughness maps and emissive are **slots this design leaves
  open** — a second and third bound texture, by the same path. *My City* needs
  them; nothing needs them today, so nothing implements them.
- Sorting by material means two objects with the same material draw together
  regardless of where they are. For opaque geometry that is free; for
  transparency it is wrong, which is why transparency is named above as its own
  ordering rather than left implicit.
