<!--
  SPDX-License-Identifier: MIT
  Copyright (c) 2026 Maifee Ul Asad
-->

# Procedural generation

| Field | Value |
|-------|-------|
| Author | Maifee Ul Asad |
| Status | Accepted |
| Date | 2026-12-27 |
| License | MIT |

---

## MUA Engine is programming-first

Most engines are **editor-first**: the authoritative description of a game is a
scene file, and code is attached to objects that an artist placed. The editor is
the product; the API is what the editor happens to expose.

MUA Engine inverts that. **Code is the authoritative description.** A scene is a
function that produces entities, meshes and materials. An editor, when one
exists, is a viewer and a tweaker of that function's inputs — not the place the
truth lives.

Procedural generation is therefore **in the core runtime**
([`mua-procgen`](https://github.com/MUAEngine/core/tree/main/crates/mua-procgen)),
not an extension. A programming-first engine where content generation is an
optional add-on has not made the claim mean anything.

### Programming-first is not programming-only

A fair reading of the above is "the engine refuses to open files", and for a
while that is what it meant in practice: the engine could generate a torus from
mathematics and could not open a torus somebody had modelled.

That is a misreading of the claim. Procedural generation decides **how scenes
are composed** — by code, from a seed, reproducibly. It does not claim that
every polygon in them was derived from a formula. A terrain generator still
needs a rock to scatter, and nobody writes a rock as a vertex list.

So mesh import exists, in [`assets`](https://github.com/MUAEngine/assets),
deliberately **outside the core** —
[ADR-0011](../adr/0011-asset-import-scope.md). The distinction the engine
actually holds to is about *authority*, not about file formats: an imported
mesh is an input to a generator, never the authoritative description of a
scene.

### What follows from this

| Consequence | Why |
|-------------|-----|
| A world is a seed, not a directory | Eight bytes instead of gigabytes |
| A bug is reproducible from its seed | No "it only happens in level 3" |
| Content scales without artists | The constraint becomes design, not production |
| Version control stays small | Code diffs; a 2 GB heightmap does not |
| Generation can be parallel and out of order | Chunks never coordinate |

---

## The one guarantee everything rests on: determinism

**Every generator is a pure function of its seed and parameters.** Same inputs,
bit-identical output — on every run, every thread, and every tier-1 platform.
Nothing reads the clock, the thread id, the address of anything, or a global
counter.

This is not a convenience. Without it, none of the consequences above hold:

- A world cannot be stored as a seed if the seed does not fully determine it.
- Chunks generated in parallel will not agree at their shared edges.
- Replay (NFR-06) breaks the moment procedural content enters a scene.
- A bug report cannot be reproduced.

### How it is achieved

1. **Coordinate-hashed noise, not a gradient table.** Value at a point depends
   only on the integer lattice around it and the seed. There is no traversal
   order, so there is no traversal-order dependence.
2. **Splittable random streams.** `Rng::split(seed, x, y)` derives an
   independent generator from a coordinate. Chunk `(12, 34)` can be generated on
   any thread at any time without reference to any other chunk.
3. **A fixed, documented PRNG.** PCG32, implemented in the repository rather
   than taken from a dependency — see the trade-off below.
4. **No global state and no allocation** inside generators, so they are usable
   in the frame loop.

### How it is verified

Determinism is asserted by tests, not by convention:

| Test | Asserts |
|------|---------|
| `chunked_sampling_matches_whole_field_sampling` | Sampling a 64×64 region as sixteen 16×16 chunks equals sampling it whole |
| `chunked_terrain_seams_match` | Shared edge vertices of adjacent chunks are identical, so seams do not crack |
| `parallel_sampling_matches_sequential` | Four-thread sampling is bit-identical to single-thread |
| `split_is_a_pure_function_of_its_coordinate` | `(x,y)` does not alias `(y,x)`, and the seed matters |
| `terrain_is_deterministic` | The same seed and parameters give a byte-identical mesh |

---

## What exists today

| Module | Contents |
|--------|----------|
| `Rng` | PCG32: `next_u32/u64/f32`, unbiased `range_u32` (Lemire), `shuffle`, `pick`, `split`, `with_stream` |
| `noise` | Value noise 1D–3D with cubic interpolation; `Fbm` with configurable octaves, frequency, persistence, lacunarity |
| `mesh` | `MeshBuilder`, area-weighted normal recomputation, `grid`, `terrain_grid`, `terrain_grid_with`, `cube`, `uv_sphere`, `Mesh::validate` |

Demonstrated end to end by
[`samples/terrain`](https://github.com/MUAEngine/samples/tree/main/examples/terrain):
noise → heightmap → mesh → elevation colouring → rendered image, with no asset
files, from one 64-bit seed.

---

## Design decisions worth stating

### Structure-of-arrays in `Mesh`

Positions, normals and UVs are separate arrays rather than an array of vertex
structs. A pass that needs only positions — shadows, collision, bounds — should
not drag normals and UVs through the cache with them.

Note the deliberate inconsistency: the RHI's `Vertex` **is** interleaved,
because a vertex shader reads all of a vertex's attributes together. The layout
follows the access pattern in both cases, which is the actual rule; identical
layouts everywhere would be the mistake.

### Our own PRNG rather than a dependency

A dependency may change its generator between versions. For a seed-based
engine that is not a patch release — it silently changes **every procedurally
generated world**, and every seed a user has saved.

The cost: we maintain a PRNG, and a change to it is a breaking change to all
content. The test suite pins the algorithm, and altering it requires an ADR.

### Value noise rather than Perlin or simplex

Value noise with a smoothstep interpolant is adequate for terrain, has no
patent history, and is trivial to verify. Gradient noise has better visual
characteristics at high frequencies and is a likely later addition — as an
*additional* function, not a replacement, since replacing it would change
existing worlds.

### Normalized fractal output

`Fbm` divides by total amplitude, so output stays in `[-1, 1]` regardless of
octave count. Adding octaves adds detail, not magnitude, which means a terrain
can be given more detail without its scale changing underneath the designer.

---

## Honest limits

- **No gradient (Perlin/simplex) noise yet.** Value noise shows mild axis
  alignment at high frequencies.
- **No erosion, no biomes, no rivers, no caves, no L-systems, no wave-function
  collapse.** The primitives exist; the interesting algorithms do not.
- **No GPU generation.** Everything runs on the CPU. Noise is embarrassingly
  parallel and an obvious compute-backend candidate at `2027.06`.
- **No streaming or chunk management.** `Rng::split` makes chunked generation
  *possible* and the seam tests prove it *correct*, but nothing manages chunk
  lifetime, budget or eviction yet.
- **Meshes are generated whole.** No level of detail, no incremental refinement.
- **Imported geometry is static props only.** OBJ carries no transforms, units
  or animation ([ADR-0011](../adr/0011-asset-import-scope.md)); skinned and
  animated meshes wait for glTF.

---

## Requirements

Added to the [requirements](03-requirements.md) register.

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
