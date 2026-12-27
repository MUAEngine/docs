<!--
  SPDX-License-Identifier: MIT
  Copyright (c) 2026 Maifee Ul Asad
-->

# ADR-0012: The asset system, and decoding textures

| Field | Value |
|-------|-------|
| Author | Maifee Ul Asad |
| Status | Accepted |
| Date | 2026-12-27 |
| Amends | [ADR-0011](0011-asset-import-scope.md) |
| Superseded by | — |

## Context

[ADR-0011](0011-asset-import-scope.md) put **import** outside the core and said
two things that this ADR changes:

> No image decoding. A material carries a texture *path*. Decoding is a separate
> concern and the renderer has no texture path yet.

Both halves have moved. The renderer now samples textures, and "a separate
concern" turned out to mean "in the same crate, in its own module" rather than
"somewhere else later" — a texture is useless without the model that references
it, and splitting them across repositories would mean versioning two things that
only ever change together.

The larger gap was that importing was all there was. A file could be parsed and
never *held*: ask for the same model twice and it was parsed twice, nothing
tracked whether it was still in use, and changing a file on disk meant
restarting. That is the difference between a parser and an asset system.

## Decision

### The system is in `core`; the formats stay out of it

| Crate | Repository | Layer | Knows about |
|-------|-----------|-------|-------------|
| `mua-vfs` | core | L1 | Paths and mounts. No formats |
| `mua-asset` | core | L2 | Storage, lifetime, dependencies, reload. **No formats** |
| `mua-assets` | assets | L2 | OBJ, MTL, glTF, PNG. No storage |

`mua-asset` is generic over a `Loader` trait implemented outside it. That is
what keeps a file format from reaching the core: the core knows that *something*
turns bytes into a `T`, and never what.

### One store per type, not a type-erased registry

`Assets<T>`, one per asset type, rather than a registry of `Box<dyn Any>`.
[ADR-0009](0009-compile-time-polymorphism.md)'s reviewer test asks whether the
implementation is known at compile time: a mesh store holds meshes, so it is.
Erasure would buy a prettier `server.load()` at the cost of a downcast on every
access, for no gain a caller can see.

### Handles are reference-counted; weak handles are `Copy`

`Handle<T>` keeps its asset alive and is cheap to clone. `WeakHandle<T>` is a
`Copy`, generational index that does not — for a component in the ECS, where a
`Copy` field is worth more than an ownership claim, and where the thing that
owns an asset is a level or a system rather than each entity that draws it.

**Dropping the last handle does not free the asset.** `Assets::collect` does,
when it is called. Freeing at drop would turn the frame where one level unloads
before the next loads into a reload of everything they share.

### A failed reload keeps the old asset

Saving a broken file must not make the thing disappear from the running game —
which is exactly when hot reload would be least welcome. The failure is
reported, the stamps move forward so the same broken file is not retried every
frame, and the next *edit* is tried again.

### Reloading follows dependencies

A loader declares what its asset reads besides itself. A model whose texture
changed has not changed, and reloading only the texture would leave the model
holding the old one.

### VFS paths cannot escape a mount

`..` is **rejected rather than resolved**. Absolute paths and drive letters are
refused. After joining, the resolved path is checked to still be inside the
mount root, which is what stops a symbolic link leading out of it.

This is not tidiness. A game that loads a path from a save file, a level, a mod
manifest or a network message is one `../../` away from reading whatever the
process can read. Rejecting rather than resolving is deliberate too: `a/../b`
names `b`, but a path that needs resolving came from somewhere that should have
resolved it, and accepting one form of escape means arguing about the rest.

### Mounts shadow in reverse order

The most recently mounted source wins, so base content plus a patch or a mod
directory on top behaves the way everyone expects. First-mount-wins would make
an override impossible without unmounting.

### Textures: PNG is decoded here, JPEG is not

PNG is what glTF files carry, it is lossless — which matters for a normal map in
a way it does not for a photograph — and it is decodable in a few hundred lines
on top of an inflater this project can also read end to end.

JPEG is Huffman-coded DCT blocks, chroma subsampling, progressive scans and
four common colour transforms. A correct decoder is thousands of lines and a
subtly incorrect one produces an image that looks fine until it does not. The
error names JPEG rather than saying "unknown format", because "this is a JPEG
and JPEG is not supported" is actionable.

DEFLATE and the JSON reader are written here for the same reason, which is worth
stating once: **this is the code that walks over attacker-controlled data.**
`unsafe_code = "forbid"` plus a dependency a person can read in one sitting is
worth more here than a few percent of throughput. Where that reasoning does not
hold the engine takes the dependency — `naga` and `ash` both replace a C SDK,
which is a different trade entirely.

### Sampling is additive in the RHI

`upload_texture` and `draw_indexed_textured` have default implementations: the
upload refuses and the textured draw ignores the texture and draws untextured.
`Capabilities::texture_sampling` says which backends mean it. A backend without
a sampler path says so rather than accepting an upload and quietly drawing
black, which looks like a broken texture instead of a missing feature.

The CPU rasterizer samples **bilinearly, wrapping**, because it is the
correctness oracle: GL and Vulkan filter linearly by default and glTF's default
sampler repeats, so an oracle that disagreed with every real backend by
construction could not tell a filtering difference from a bug.

## Alternatives considered

| Alternative | Why rejected |
|-------------|--------------|
| One type-erased `AssetServer` with `Box<dyn Any>` | A downcast on every access, against ADR-0009's rule, for ergonomics only |
| `Handle<T>` as a plain `Copy` index, with manual free | Every caller then owns lifetime bookkeeping, and the bug is invisible until something renders a freed mesh |
| Free at drop, no `collect` | Makes the handover between two owners into a reload |
| A failed reload drops the asset | The file is broken *and* the game is now missing a model. One problem at a time |
| Resolve `..` in VFS paths | Accepting one escape means arguing about the rest, and the resolved form is a better input anyway |
| First mount wins | Overrides become impossible without unmounting |
| Depend on `image` and `serde_json` | Reasonable, and the engine would be shorter. Declined specifically for the crate that parses untrusted files; the trade is stated above and is not a criticism of either crate |
| Vendor a JPEG decoder | Thousands of lines whose failure mode is a plausible-looking wrong image |
| Make texture sampling a required RHI method | Breaks every backend that has not grown a sampler path, for no benefit over a default plus a capability flag |

## Consequences

### Positive
- An asset is loaded once however many times it is asked for, and a reload
  reaches whatever depends on it.
- Content can be overridden without touching the game: mount something on top.
- A path from untrusted input cannot read outside the content directory, and
  there is a test with a real symlink.
- Textures work end to end, verified in `samples/gltf_viewer` by asserting the
  texture *reached the frame* rather than that the program exited zero.

### Negative
- **Two more crates to version against each other.**
- `collect` is manual, so an application that never calls it never frees. The
  alternative was worse, and the method name says what it does.
- Hot reload compares timestamps and sizes, which is not a guarantee: a content
  hash would be, and costs a full read of every watched file every poll.
- **JPEG will be asked for.** The answer is documented rather than deflected.
- GL and Vulkan advertise no sampling, so the textured path is CPU-only today.
  That is the next piece of work in `render`.

### Neutral
- `Scene` still has no node hierarchy; glTF's is flattened at import. That stays
  true until skinning needs it, as ADR-0011 said.

## Revisiting

Reopen the JPEG decision if a permissively licensed, auditable, pure-Rust
decoder becomes something this project would rather depend on than avoid.
Reopen the type-erasure decision if the number of asset types makes one store
per type genuinely unwieldy — the count, not the aesthetics, is the trigger.
