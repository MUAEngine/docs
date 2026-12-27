<!--
  SPDX-License-Identifier: MIT
  Copyright (c) 2026 Maifee Ul Asad
-->

# ADR-0010: Configurable backend matrix

| Field | Value |
|-------|-------|
| Author | Maifee Ul Asad |
| Status | Accepted |
| Date | 2026-12-27 |
| Amends | [ADR-0007](0007-rhi-and-backend-selection.md) |
| Superseded by | — |

## Context

[ADR-0007](0007-rhi-and-backend-selection.md) rejected OpenGL outright, on the
grounds that it is deprecated on macOS, cannot record command buffers from
multiple threads, and has a weak compute story.

That reasoning is correct about OpenGL's *ceiling* and wrong about its *role*.
The project requires backends to be **configurable per platform** — OpenGL,
OpenCL or Vulkan on Ubuntu; OpenGL or a native API on Windows — and there are
good reasons for that beyond the ceiling:

1. **Reach.** OpenGL 4.3 runs on hardware and drivers where Vulkan does not,
   including older GPUs, virtual machines, and remote sessions. A Vulkan-only
   engine simply does not start on a meaningful fraction of real machines.
2. **Bring-up.** A GL backend is roughly a tenth of the work of a Vulkan
   backend and is far easier to debug. Having one makes every *other* layer
   testable long before Vulkan is correct, which materially de-risks the
   schedule (R1, R3).
3. **Compute portability.** OpenCL reaches AMD, Intel and Nvidia from one
   source, where CUDA reaches one vendor. Having OpenCL alongside CUDA makes
   invariant I4 cheap to honour rather than aspirational.
4. **[ADR-0009](0009-compile-time-polymorphism.md) makes extra backends nearly
   free to carry.** A backend that is not compiled in costs nothing — not a
   branch, not a byte. The objection "more backends means more runtime
   overhead" does not apply under compile-time dispatch.

## Decision

The RHI supports a **matrix of backends, each independently selectable at
compile time and rankable at runtime.**

### Graphics backends

| Backend | Feature | Platforms | Role |
|---------|---------|-----------|------|
| `null` | always | all | Headless testing. Never absent. |
| `gl` | `gl` | Linux, Windows | **Compatibility and bring-up.** OpenGL 4.3 core. |
| `vulkan` | `vulkan` | Linux, Windows | **Performance.** The primary target. |
| `d3d12` | `d3d12` | Windows | Native Windows performance path. |
| `metal` | `metal` | macOS | Native macOS path. |

### Compute backends

| Backend | Feature | Platforms | Role |
|---------|---------|-----------|------|
| `cpu` | always | all | Reference implementation and correctness oracle. |
| `opencl` | `opencl` | all | **Portable GPU compute.** AMD, Intel, Nvidia. |
| `cuda` | `cuda` | Linux, Windows | Highest performance on Nvidia. |
| `rhi` | with any GPU backend | all | Compute shaders through the graphics device. |

### Rules

1. **Compile-time selection by Cargo feature.** `--features vulkan,cuda` builds
   exactly those. Absent backends do not exist in the binary.
2. **Runtime selection from a ranked candidate list**, falling back in order,
   with the chosen backend and the *reason* for the choice logged. Default
   graphics ranking: `vulkan > d3d12 > metal > gl > null`. Default compute
   ranking: `cuda > opencl > rhi > cpu`.
3. **A capability query, not a version check.** Backends differ in kind, not
   merely in degree — GL has no explicit barriers, Vulkan has no implicit
   state. Features are advertised through a `Capabilities` struct, and the
   frame graph adapts its strategy to it rather than assuming the Vulkan model
   everywhere.
4. **Tiered feature levels.** A capability absent on a backend disables the
   feature that needs it on that backend, with a logged explanation. It does
   not fail the build and does not silently render incorrectly.
5. **The CPU compute backend is the oracle.** Every kernel's parity test
   compares GPU output against the CPU implementation. This is how invariant
   I4 is enforced in practice.
6. **GL is explicitly a ceiling-limited backend.** Multi-threaded command
   recording (FR-21) and bindless (FR-23) are advertised as unsupported there.
   Code must handle that, which is exactly what makes the abstraction honest.

## Alternatives considered

| Alternative | Why rejected |
|-------------|--------------|
| Vulkan only, as ADR-0007 decided | Does not start on a large set of real machines, and gives no cheap bring-up path. The reach argument was underweighted. |
| GL only | Caps the engine below its stated performance goals permanently. |
| `wgpu` to cover everything | Already declined in ADR-0007 for frame-graph and CUDA-interop reasons; those reasons are unchanged. |
| OpenCL only, no CUDA | Gives up measurable performance on the most common discrete GPUs for no portability gain, since OpenCL is already the portable path. |
| Runtime plugin backends (shared libraries) | Forfeits compile-time dispatch and inlining, which ADR-0009 makes the foundation of the design. |

## Consequences

### Positive
- The engine starts on substantially more hardware.
- A cheap bring-up path: GL first makes every layer above it testable before
  Vulkan is correct, which attacks R3 directly.
- Compute is genuinely portable, so I4 stops being a tax and becomes a
  property.
- Carrying many backends costs nothing at runtime (ADR-0009).
- Capability-driven design forces the abstraction to be honest about
  differences instead of pretending they are absent.

### Negative
- **More backends to maintain and keep at parity.** This raises R3 rather than
  lowering it, and it is the real cost. Mitigated by the CPU oracle, the
  capability model, and GL's explicitly limited scope.
- The capability matrix is a combinatorial testing surface, and we cannot test
  all of it locally (R5).
- GL's different resource model means the frame graph needs two strategies —
  explicit barriers where available, implicit ordering where not.

### Neutral
- Supersedes ADR-0007's rejection of OpenGL. The rest of ADR-0007 — own RHI,
  abstract up not down, `wgpu` declined — stands unchanged.

## Revisiting

Reopen if the GL backend's divergence from the explicit model begins distorting
the RHI for the backends that matter most. The remedy would be to freeze GL at
a reduced capability tier, not to broaden the abstraction further.
