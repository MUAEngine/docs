<!--
  SPDX-License-Identifier: MIT
  Copyright (c) 2026 Maifee Ul Asad
-->

# ADR-0009: Compile-time polymorphism as the default dispatch strategy

| Field | Value |
|-------|-------|
| Author | Maifee Ul Asad |
| Status | Accepted |
| Date | 2026-12-27 |
| Supersedes | — |
| Amends | [ADR-0006](0006-ecs-core-with-oop-seams.md) |
| Superseded by | — |

## Context

[ADR-0006](0006-ecs-core-with-oop-seams.md) argued that object orientation is
too expensive on hot paths, and reached for data-oriented design. That argument
was **imprecise in a way that matters**: the cost it described is the cost of
*dynamic* dispatch — a vtable load, an indirect branch, and an optimization
barrier — not the cost of object orientation.

Object orientation is encapsulation, substitutability and information hiding.
None of those require a vtable. When a seam is resolved at compile time —
monomorphized generics, associated types, const generics, `impl Trait` — the
abstraction is **free at runtime and better than free at compile time**:

- No vtable load, no indirect branch, no dispatch at all.
- The optimizer sees through the seam. It inlines across it, then constant-folds,
  dead-code-eliminates and vectorizes the *fused* path — producing code that is
  frequently better than the concrete code a person would have written by hand,
  because the person cannot specialize every call site.
- Backends that are not compiled in cost nothing: not a branch, not a byte.

This is what "OOP with compile-time build" means, and it dissolves the tension
ADR-0006 treated as fundamental. OOP is also how the engine stays pleasant to
develop against (goal G2) — which is the point of it.

## Decision

**Compile-time polymorphism is the default. Dynamic dispatch is the exception
and must be justified.**

### 1. Seams are generic by default

Every seam in ADR-0006's table is expressed as a trait with associated types,
and consumers are generic over it:

```rust
pub trait Device: Sized + 'static {
    type Buffer:        Buffer;
    type CommandBuffer: CommandBuffer<Device = Self>;
    fn create_buffer(&self, desc: &BufferDesc) -> Result<Self::Buffer, DeviceError>;
}

// Monomorphized per backend. No dispatch, fully inlinable.
pub fn record_frame<D: Device>(device: &D, graph: &FrameGraph) -> Result<(), DeviceError> { /* … */ }
```

Associated types rather than type parameters, so that a backend's resource
types are *determined* by the backend and cannot be mismatched.

### 2. There is exactly one dynamic boundary, and it is at the top

Runtime backend selection (FR-20, and the configurable backend matrix of
[ADR-0010](0010-configurable-backend-matrix.md)) requires *some* runtime choice.
It happens **once, at startup, at the outermost layer**, as an enum over the
compiled-in backends:

```rust
pub enum AnyDevice {
    #[cfg(feature = "vulkan")] Vulkan(VulkanDevice),
    #[cfg(feature = "gl")]     Gl(GlDevice),
    Null(NullDevice),
}
```

Dispatch through that enum is a jump table, taken **once per frame**, not once
per draw — and each arm is a monomorphized, fully inlined call into concrete
backend code. Enum dispatch rather than `dyn Trait` because it keeps every arm
statically known, keeps the type sized, and lets the optimizer specialize
inside each arm.

Beneath that single boundary, everything is static.

### 3. `dyn` requires a written reason

`dyn Trait` is permitted only where the set of implementations is genuinely
open at runtime and unknown at compile time. In practice that is two places:

| Permitted `dyn` | Why |
|-----------------|-----|
| Extensions (FR-51) | A shared library loaded at runtime. Its type cannot be known when the engine is compiled. |
| Profiler sinks | Set by the host application; cost is irrelevant at trace granularity. |

Anywhere else, a `dyn` in a review needs a comment saying why monomorphization
was not possible. "It was easier" is not a reason.

### 4. Component storage remains data-oriented

ADR-0006's **data layout** conclusions are unchanged and are not what this ADR
amends. Compile-time dispatch removes the dispatch cost; it does not change
what the memory hierarchy rewards. Columnar storage, hot/cold component
separation and cache-line discipline all stand, because a cache miss costs the
same whether or not the call that caused it was devirtualized.

What changes is that **systems may now be generic**, and the per-batch
"polymorphism once per batch, never per element" rule from ADR-0006 is relaxed:
with monomorphization, polymorphism per *element* is also free, because there
is no polymorphism left in the generated code.

### 5. The reviewer test, replacing ADR-0006's

ADR-0006 asked: *once per entity, or once per subsystem?*

That question is superseded by:

> **Is the implementation known at compile time?**
> Yes → generic. Monomorphize it; the abstraction is free.
> No → is it genuinely open at runtime?
>   Closed set → enum dispatch at the outermost layer.
>   Genuinely open → `dyn`, with a comment saying why.

## Alternatives considered

| Alternative | Why rejected |
|-------------|--------------|
| Keep ADR-0006 as written | It conflates OOP with dynamic dispatch and would push the codebase away from abstractions that cost nothing. It makes the engine less pleasant to work with for no performance gain. |
| `dyn Trait` everywhere for backends | One vtable indirection per call, and — worse — an optimization barrier that blocks inlining and vectorization across the seam. The cost is not the branch; it is everything the optimizer then cannot do. |
| Generic all the way to `main()`, no enum | Would force the backend choice to be a compile-time constant, so one binary could not fall back from Vulkan to GL. Breaks the configurable-backend requirement. |
| CRTP-style static polymorphism (the C++ idiom) | What Rust generics already are, with better ergonomics and real bounds. Relevant only inside `native`'s C++. |
| Trait objects behind an inlining-friendly shim (enum\_dispatch crate) | Right idea, and we implement it directly rather than taking a dependency for a macro. |

## Consequences

### Positive
- Abstractions at seams cost nothing at runtime, so there is no incentive to
  skip them for speed. This is the main point: **the ergonomic choice and the
  fast choice become the same choice** (goal P1, "make the right thing the
  obvious thing").
- The optimizer fuses paths across seams — inlining, constant folding,
  vectorization — frequently beating hand-written concrete code.
- Backends not compiled in cost nothing at all.
- Type errors replace runtime mismatches: a Vulkan buffer cannot reach a GL
  device, because the associated types differ.

### Negative
- **Compile times rise**, and monomorphization is the main reason engine builds
  get slow. This is the real cost, and it is paid continuously. Mitigated by
  keeping generic functions thin and pushing bulk work into non-generic inner
  functions (`fn outer<D: Device>` calling `fn inner(&dyn …)`-free concrete
  helpers), and by watching NFR-02 (10-second incremental rebuild) as a
  regression signal.
- **Binary size grows** with each monomorphized instantiation.
- Generic code is harder to read, and error messages are worse.
- The enum must be updated when a backend is added — a small, visible cost, and
  preferable to the alternative.

### Neutral
- Public API gains type parameters. The C ABI does not: it stays concrete and
  opaque, because C has no generics. The enum boundary is also where the ABI
  attaches.

## Revisiting

Reopen if incremental rebuild time breaches NFR-02 and profiling attributes it
to monomorphization rather than to dependency count. The remedy would be
selective erasure at cold seams, not a return to dynamic dispatch generally.
