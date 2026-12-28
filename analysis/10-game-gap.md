<!--
  SPDX-License-Identifier: MIT
  Copyright (c) 2026 Maifee Ul Asad
-->

# What four games need that the engine does not have

| Field | Value |
|-------|-------|
| Author | Maifee Ul Asad |
| Status | Living document |
| Date | 2026-12-29 |
| License | MIT |

---

## Why measure against named games

"Is the engine good enough yet" has no answer. "Can it draw Beach Head" has one,
and the answer names the missing part rather than a percentage.

Four targets, chosen because each one fails for a *different* reason:

| Game | Why it is on the list |
|------|-----------------------|
| **Slicer 2D** | The author's own, 2D, finished. The nearest thing to shippable. |
| **Beach Head** | A fixed-gun arcade shooter: many textured models, explosions, no free camera. |
| **Virtua Cop 2** | A rail shooter: the aiming is a ray, the enemies are animated. |
| **My City** | The author's own night-driving open world: shadows, post-processing, vehicles. |

Two of these are the author's earlier work and two are commercial titles from
studios with teams and years. Comparing against both is the point. A target you
have already hit once tells you what *finished* means; a target somebody else
hit tells you what the bar is. Neither is a verdict on the person measuring —
the only thing being measured is the engine, and the measurement is only useful
when the number is honest.

---

## What exists · measured 2026-12-28

Not estimated. Every row was checked against the code on this date.

| | |
|---|---|
| Loop | window, keyboard and mouse, fixed timestep, audio output, HUD |
| 3D | GL on screen, CPU rasterizer as the oracle, Vulkan offscreen |
| Import | OBJ with MTL, glTF and GLB with textures, PNG decode, all through a sandboxed VFS |
| Scene | hierarchy, lowering to a flat IR, a file format, an editor with viewport, undo, picking and a translate gizmo |
| 2D | sprite batching, atlas, frame animation, a bitmap font, billboards |
| Simulation | rigid bodies (sphere and AABB), friction, angular dynamics, sleeping |
| Audio | a mixer with spatialization, on a real device |
| Plumbing | a frame graph with per-pass read/write/depth declarations, a profiler with percentiles |
| Math | ray through a pixel, ray against a triangle, closest point on a line |

## Where each game stands

| Game | Standing | What stops it |
|------|----------|---------------|
| **Slicer 2D** | Closest | ~~No sound-file decoder, no particles.~~ Both closed. |
| **Beach Head** | Roughly half | ~~One texture per draw, no particles, no animation playback.~~ All three closed; needs content now. |
| **Virtua Cop 2** | Engine gaps closed | The light gun is **solved**, characters animate skinned. What is left is content and game logic. |
| **My City** | Furthest | No shadows, no post-processing, no vehicle physics, no culling or streaming. |

---

## The four gaps, in the order they will be closed

The order is not importance, it is **dependency and leverage**: each one unlocks
more of the four games than the next, and the earlier ones are what the later
ones are built on.

### ~~1 · A material system~~ · done 2026-12-28

Today the renderer binds **one texture per draw**. The glTF sample says so in a
comment and then does it: it searches for the first base-colour texture in the
file and draws the whole model with it. A model with a body texture and a glass
texture renders as one of them.

Every 3D game on the list needs per-material binding, and anything with scene
scale needs draws **batched by material** so the count does not follow the
object count. This is the single hardest limit in the renderer and it blocks
three of the four games.

Built so it extends: the same binding that carries a base colour carries a
normal map and a roughness map when *My City* needs them, without a second
system.

**Landed.** [ADR-0013](../adr/0013-material-system.md) records the decisions.
A material table owns the GPU textures and shares them, draws are sorted into
one group per material so bind count follows material count rather than object
count, and the base colour is a uniform in the GL backend and in the CPU
oracle both. The glTF sample that carried the comment about one texture per
draw now renders a model split into a red half and a blue half with both
colours present, in two draw calls rather than six.

### ~~2 · A particle system~~ · done 2026-12-28

Nothing exists. No explosions, no muzzle flashes, no dust, no hit effects —
which is most of what an arcade shooter *feels* like. Beach Head is explosions
with a gun in front of them.

Billboards already exist and are already sorted, which is the drawing half.
What is missing is emitters, lifetimes, and per-particle simulation.

Built so it extends: the same emitter that throws sparks throws rain and
headlight dust for *My City*.

**Landed**, as `mua-particles`. An emitter owns a fixed pool and never
allocates while running; when it is full, emission is dropped and counted.
Each one owns a seeded RNG, so an effect is reproducible in a test rather than
eyeballed.

### ~~3 · Animation~~ · done 2026-12-29, rigid and skinned

`mua-assets` states its own limit: *"Skinning, animation, morph targets, cameras,
lights — ignored"*. A glTF model is imported as a rigid shape.

Two halves, and they are not the same difficulty:

- **Rigid hierarchy animation** is cheap from here. The scene graph is already
  the structure animation drives, and the `articulated` sample animates one by
  hand today. It needs clips, samplers and a player.
- **Skinning** needs joints and weights in the vertex format, a skin palette,
  and a vertex path that uses them.

Virtua Cop 2 and Beach Head both stop here: an enemy that does not animate is a
sliding statue.

**The first half landed.** glTF translation, rotation and scale channels import
with linear, step and cubic-spline interpolation, and a `Player` applies a clip
to a live hierarchy. A segmented character — the kind a 1990s arcade game
used — animates correctly today.

**Skinning landed too**, on the CPU
([ADR-0014](../adr/0014-cpu-skinning.md) says why rather than in a vertex
shader): joints, weights and inverse bind matrices import, a `Palette` builds
the pose from the live hierarchy each frame, and `skin_into` deforms vertices
with it. The skeleton *is* the scene, so a joint inherits its parent's motion
with no second hierarchy to keep in step.

What is deliberately not done is **GPU** skinning. The decision is written down
with what would reverse it: a measurement, not an opinion.

### ~~4 · Audio file decoding~~ · WAV done, Ogg container done, codecs open

The mixer and the spatialization are real. `Sound` takes raw `f32` samples and
nothing anywhere decodes a file, so a gunshot has to be synthesized in code.

WAV first, because it is a header and a block of samples and it is what a sound
designer exports without being asked. Compressed formats after.

**WAV landed**: PCM at 8, 16, 24 and 32 bits, 32- and 64-bit float, any channel
count, and `WAVE_FORMAT_EXTENSIBLE`, which is what a 24-bit export from most
tools actually is.

**The Ogg container reads**, CRC-checked and packet-reassembled, and
`audio::decode` routes a file by content and refuses an Ogg, MP3 or FLAC **by
name** with what to do instead.

**The Vorbis and MP3 codecs are still open**, and are a different size of job:
roughly two thousand lines each of codebooks, floors, residues and an MDCT.
The container was the half that could be finished *and verified* with
synthetic data; the synthesis half needs a reference recording to check
against, and shipping an unverified MDCT is the kind of code this project does
not ship. Named here so the omission stays deliberate.

---

## What the four unlocked

| Game | Before | Now |
|------|--------|-----|
| **Slicer 2D** | sound had to be synthesized in code; no particles | both closed — the nearest thing to shippable, and now shippable-adjacent |
| **Beach Head** | one texture per model, no explosions, no animation | all three closed for segmented models; needs content, not engine |
| **Virtua Cop 2** | aiming solved, enemies were sliding statues | **closed** — skinned and segmented characters both animate |
| **My City** | furthest | unchanged — shadows, post-processing and vehicle physics are its gaps, not these |

## Below those

Named so they are deliberate omissions rather than oversights:

- **No frustum culling and no draw sorting** in the scene IR. Fine at the
  current scale, not at city scale.
- **No gamepad.** A light gun is a mouse, so this blocks none of the four.
- **No shadows and no post-processing.** The frame graph exists, which is the
  precondition; the passes do not.
- **No vehicle physics.** Needs oriented boxes first, which the physics
  repository records as its own limit.

## How this document changes

Each gap gets struck through when its tests pass, with the date. When a game
becomes buildable, it says so here and the roadmap points at this file rather
than repeating it.
