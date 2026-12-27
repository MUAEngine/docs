<!--
  SPDX-License-Identifier: MIT
  Copyright (c) 2026 Maifee Ul Asad
-->

# ADR-0002: Rust-first core behind a stable C ABI

| Field | Value |
|-------|-------|
| Author | Maifee Ul Asad |
| Status | Accepted |
| Date | 2026-12-27 |
| Supersedes | — |
| Superseded by | — |

## Context

The project brief names Rust, C++, C, CUDA and Make. That list says what is
permitted, not what owns which layer. Someone has to decide which language
holds the core runtime, because that choice determines how every other piece
attaches.

Two facts shape the decision:

1. An engine's performance and its crashes both come from the same place: a
   job system mutating shared component storage from many threads. That code is
   where correctness is hardest and where review is least reliable.
2. Essentially all graphics and simulation middleware — the CUDA toolkit,
   DXC, PhysX, Assimp, vendor SDKs — is C or C++. That gravity cannot be
   wished away.

Requirement FR-50 and goal G4 add a third constraint: the engine must be
embeddable from any language, inside a host application's own event loop.

## Decision

**The core runtime is Rust.** ECS, job system, frame graph, asset system, RHI
abstraction, GUI and tooling are Rust.

**C++ is confined to `native`**, where it hosts CUDA host code and vendor SDK
integration. C++ types never cross a repository boundary.

**C is the public interface.** The engine's public surface is a C ABI
(`mua_abi`, all symbols prefixed `mua_`), because C is the only ABI every
language agrees on. The ABI is versioned and checked at load.

**CUDA is a backend, never a requirement.** Every CUDA kernel has a portable
equivalent (invariant I4).

**Make orchestrates** Cargo and CMake, and compiles nothing itself.

Rules at the boundary, binding:

1. `native` exports C only.
2. `-sys` crates are `bindgen`-generated at build time, never hand-edited,
   never mixed with logic.
3. Each `-sys` crate has exactly one safe wrapper crate; `unsafe` does not
   escape it.
4. Each type crossing the boundary is documented as Rust-owned or C-owned.
   Shared ownership across the boundary is banned.
5. Every `extern "C"` entry point wraps its body in `catch_unwind` and returns
   an error code. A panic unwinding into C is undefined behaviour.
6. Stable Rust only. Nightly-only features are not worth an unreproducible
   build.

## Alternatives considered

### C++ core with Rust tooling
The conventional choice, and the one every surveyed engine made (ezEngine,
Flax, ash-engine). It removes the FFI boundary from the hot path entirely and
gives direct access to all middleware.

Rejected because it gives up the one property that most helps a small team: a
compiler that rejects data races in the scheduler. With one maintainer and no
hosted CI (ADR-0005), "we will be careful" is not a plan. C++20 plus sanitizers
plus `clang-tidy` is a real mitigation, but it catches bugs at runtime on paths
that were exercised; Rust catches them at compile time on paths that were not.

This is the strongest rejected alternative, and if the project fails on the FFI
tax (R2), this is the decision to reopen first.

### Rust-only, no C or C++ at all
Cleanest build, no boundary, no `unsafe` outside allocators.

Rejected because it makes CUDA unreachable as anything but raw driver-API calls,
excludes essentially all middleware, and contradicts the brief. It would also
force reimplementation of solved problems (shader compilation, mesh import),
which collides directly with R1.

### C core for maximum portability
Rejected: no generics, no RAII, no module system. At engine scale the
expressiveness loss is not repaid by the portability gain, and the portability
gain is small since both Rust and C++ already reach every tier-1 target.

### Zig
Genuinely attractive — comptime, trivial cross-compilation, excellent C
interoperability. Rejected on ecosystem maturity and because the brief does not
name it. Worth a note in five years.

## Consequences

### Positive
- Data races in the scheduler are a compile error, not a heisenbug.
- Cargo removes a whole category of dependency problem, so the build stays
  within reach of a Makefile.
- A C ABI makes the engine embeddable from anything (G4) and forces a curated,
  reviewable public surface rather than an accidental one.
- `unsafe` is confined to an auditable list of modules (NFR-03).

### Negative
- A permanent FFI tax on every native integration (R2). This is the main cost.
- Smaller Rust graphics ecosystem than C++, so more is written from scratch —
  which feeds R1.
- Fewer contributors know Rust *and* graphics than know C++ *and* graphics.
- `bindgen` at build time adds a toolchain dependency (libclang) to the
  default build.
- The C ABI constrains API evolution once it is declared stable, which is why
  non-goal N7 keeps it unstable until `2027.01`.

### Neutral
- Rust and C++ are both in the build, so both `rustfmt`/`clippy` and
  `clang-format`/`clang-tidy` configurations are maintained.

## Revisiting

Reopen if, after the `2027.03` milestone, FFI boundary maintenance is
consuming a materially larger share of effort than core development, or if
`bindgen`-generated interfaces to vendor SDKs prove unmaintainable in practice.
Reopening means a new ADR proposing a C++ core, not an undocumented drift
toward one.
