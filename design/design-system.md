<!--
  SPDX-License-Identifier: MIT
  Copyright (c) 2026 Maifee Ul Asad
-->

# MUA Engine design system

| Field | Value |
|-------|-------|
| Author | Maifee Ul Asad |
| Status | Accepted |
| Date | 2026-12-27 |
| License | MIT |

A design system here means two things, and both are in scope: the **API design
language** that every public interface follows, and the **visual design
language** the editor and debug tooling render in. One project, one set of
decisions, applied consistently.

---

# Part 1 — API design language

## Principles

### P1 — Make the right thing the obvious thing
The API that is easiest to reach for should be the one that is correct and
fast. If the fast path requires knowing a trick, the API is wrong.

### P2 — Explicit over implicit, except where implicit is provably safe
Resource lifetimes, synchronization and memory residency are explicit. Nothing
happens behind the caller's back that affects performance. The exception:
safety invariants the type system can guarantee should be guaranteed, not
documented.

### P3 — Errors are values, and they name the fix
Fallible operations return `Result`. Panics are for programmer error only —
a violated precondition, never an environmental failure. Every error message
states what to do, not only what happened.

```
bad:  "failed to create device"
good: "no graphics backend available: vulkan (SDK not found), d3d12
       (platform is linux). Install the Vulkan SDK or run with
       --backend null for headless mode."
```

### P4 — Handles, not pointers
Everything externally referenced is a generational handle. Stale handles
resolve to `None`. No API hands out a raw pointer across a subsystem boundary.

### P5 — Builders for construction, plain structs for data
Anything with more than three construction parameters, or any optional
parameter, uses a builder. Plain-data components never do.

### P6 — One way to do a thing
Convenience overloads multiply the surface and the documentation burden
without adding capability. Where a shortcut is genuinely useful, it goes in a
higher layer, not beside the primitive.

### P7 — The public surface is a cost
Every public item is a maintenance obligation and an ABI commitment. Private by
default; public only on demonstrated need.

## Naming

| Kind | Convention | Example |
|------|-----------|---------|
| Crate | `mua-<area>` | `mua-core`, `mua-rhi-vulkan` |
| Rust module, function, variable | `snake_case` | `frame_graph`, `spawn_batch` |
| Rust type, trait, enum variant | `PascalCase` | `FrameGraph`, `Device` |
| Constant, static | `SCREAMING_SNAKE_CASE` | `MAX_WORKERS` |
| C ABI symbol | `mua_<area>_<verb>` | `mua_world_spawn` |
| C ABI type | `MuaWorld`, `MuaResult` | — |
| CUDA kernel | `mua_k_<name>` | `mua_k_integrate_particles` |
| Make target | lowercase, hyphenated | `make bench-ecs` |

Verb conventions, applied uniformly:

| Prefix | Means |
|--------|-------|
| `new_` / `create_` | Allocates and returns a handle |
| `get_` | Omitted entirely — accessors are named for the thing (`device()`, not `get_device()`) |
| `try_` | Fallible variant of an otherwise infallible operation |
| `_mut` | Returns a mutable borrow |
| `_blocking` | **Stalls.** Mandatory suffix on anything that waits on the GPU or on IO. Appears in profiler traces as a stall. |
| `_unchecked` | Skips validation. Always `unsafe`. |
| `batch_` / `_batch` | Operates on many; the preferred form for anything per-entity |

## Interface shape

- A trait with one implementation is not an abstraction; it is indirection.
  Introduce the trait when the second implementation exists, unless the seam is
  one of the seven listed in [ADR-0006](../adr/0006-ecs-core-with-oop-seams.md).
- Generic over the smallest thing that works. Prefer `impl Trait` in argument
  position to a type parameter the caller must name.
- No `Default` on anything where a wrong default is expensive — graphics device
  configuration has no default, deliberately.
- Lifetimes in public API are a last resort. Prefer handles (P4).

## C ABI rules

Binding, from [ADR-0002](../adr/0002-rust-first-core-with-c-abi.md):

1. Every function returns `MuaResult`; outputs are out-parameters.
2. Every entry point wraps its body in `catch_unwind`.
3. Opaque pointers only; no struct layout crosses the boundary except
   explicitly `#[repr(C)]` plain-data types.
4. Ownership direction is documented per type, and never shared.
5. `mua_abi_version()` is checked on load.
6. Strings are UTF-8, NUL-terminated, caller-allocated for outputs with an
   explicit length query.

---

# Part 2 — Visual design language

For the editor, debug overlays and documentation. Tooling that is pleasant to
look at gets used; tooling that is not gets bypassed, and then nobody profiles
anything.

## Foundations

Design tokens are defined once, in `gui`, and consumed everywhere. No literal
colour or pixel value appears in a widget.

### Colour

Semantic tokens, not named colours. Both themes are first-class — dark is the
default because that is where this tooling lives, but light is not an
afterthought.

| Token | Role | Dark | Light |
|-------|------|------|-------|
| `bg.base` | Window background | `#0E1116` | `#FFFFFF` |
| `bg.raised` | Panel, card | `#161B22` | `#F6F8FA` |
| `bg.overlay` | Popover, modal | `#1C232B` | `#FFFFFF` |
| `bg.inset` | Input, well | `#0A0D11` | `#EEF1F4` |
| `fg.default` | Primary text | `#E6EDF3` | `#1F2328` |
| `fg.muted` | Secondary text | `#9BA7B4` | `#414951` |
| `fg.subtle` | Disabled, hint | `#6B7682` | `#8C959F` |
| `border.default` | Separator | `#2A313A` | `#D1D9E0` |
| `border.focus` | Focus ring | `#4C8EDA` | `#3A7BD5` |
| `accent.default` | Primary action | `#4C8EDA` | `#3A7BD5` |
| `status.success` | Pass, healthy | `#3FB950` | `#1A7F37` |
| `status.warning` | Over budget | `#D29922` | `#9A6700` |
| `status.danger` | Error, stall | `#F85149` | `#CF222E` |
| `status.info` | Neutral notice | `#58A6FF` | `#0969DA` |

> **Corrected 2026-12-27.** The light theme's `fg.muted` was originally
> `#636C76`, which measures **2.18:1** against `bg.raised` and fails the 3:1
> floor. The contrast test in
> [`mua-gui`](https://github.com/MUAEngine/gui/blob/main/crates/mua-gui/src/theme.rs)
> caught it. A design system whose contrast rules are not executable is a
> design system whose contrast rules are wrong somewhere.

Rules:
- **Colour never carries meaning alone.** Every status colour pairs with an
  icon or text label — roughly 1 in 12 people cannot rely on red/green.
- Body text meets WCAG AA (4.5:1) against its background; large text and
  non-text indicators meet 3:1.
- Data visualization uses its own categorical ramp, ordered for
  distinguishability under the common forms of colour vision deficiency, not
  for prettiness.

### Typography

| Token | Size / line-height | Weight | Use |
|-------|--------------------|--------|-----|
| `text.display` | 28 / 36 | 600 | Window title |
| `text.title` | 20 / 28 | 600 | Panel heading |
| `text.subtitle` | 16 / 24 | 600 | Section |
| `text.body` | 14 / 20 | 400 | Default |
| `text.caption` | 12 / 16 | 400 | Labels, hints |
| `text.mono` | 13 / 20 | 400 | Code, numbers, identifiers |

Mono is mandatory for anything numeric that will be compared across rows —
frame times, byte counts, entity IDs — with tabular figures so digits align.
A profiler table in a proportional font is unreadable, and that is a
correctness problem, not an aesthetic one.

### Spacing and geometry

A 4 px base unit: `space.1` = 4 through `space.8` = 32. Nothing in between.

| Token | Value |
|-------|-------|
| `radius.sm` / `md` / `lg` / `full` | 3 / 6 / 10 / 9999 px |
| `border.width` | 1 px |
| `control.height.sm` / `md` / `lg` | 24 / 32 / 40 px |
| `focus.ring` | 2 px, offset 1 px, `border.focus` |

Elevation is conveyed by background token and border, not by shadow. Shadows
are reserved for genuinely floating surfaces — popovers and modals — where
they communicate layering rather than decorate.

### Motion

| Token | Duration | Easing | Use |
|-------|----------|--------|-----|
| `motion.instant` | 0 ms | — | State that must feel direct |
| `motion.fast` | 120 ms | ease-out | Hover, focus |
| `motion.base` | 200 ms | ease-in-out | Panels, disclosure |

Nothing in a debug tool animates for longer than 200 ms, and anything on the
critical path of reading a number does not animate at all. `prefers-reduced-motion`
disables all of it.

## Component rules

- Every interactive control has all of: default, hover, active, focus-visible,
  disabled. A missing focus style is a bug, not a polish item.
- Keyboard reachable, in visual order, always. The editor must be fully usable
  without a mouse.
- Hit targets at least 24 × 24 px, including dense inspector rows.
- Empty states say what to do, not "no data".
- Destructive actions are visually distinct and never adjacent to their most
  common neighbour.
- Numeric fields are right-aligned with a unit; "16.7" without "ms" is a
  defect.

## Documentation presentation

- Every document opens with the metadata table shown at the top of this file:
  author, status, date, licence. A document without a status and a date cannot
  be judged for staleness (risk R7).
- Diagrams are ASCII or SVG, checked in, never an external image service.
- Tables over prose for anything enumerable.
- Trade-offs are stated. A document that lists only benefits is marketing, and
  is rejected in review.
