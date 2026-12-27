<!--
  SPDX-License-Identifier: MIT
  Copyright (c) 2026 Maifee Ul Asad
-->

# Language and build strategy

| Field | Value |
|-------|-------|
| Author | Maifee Ul Asad |
| Status | Accepted |
| Date | 2026-12-27 |
| License | MIT |

Five languages is a cost, not a feature. Each one must earn its place by doing
something the others do badly.

---

## Which language does what

| Language | Scope | Why it, and not another |
|----------|-------|-------------------------|
| **Rust** | Core runtime, ECS, job system, frame graph, assets, RHI, gui, tooling | The job system is where engines get their performance and where they get their crashes. Rust's aliasing rules make a work-stealing scheduler over shared component storage reviewable rather than merely testable. Cargo also removes an entire class of dependency problem. |
| **C++** | CUDA host code, vendor SDK integration, anything whose upstream is C++ | Not by preference — by gravity. PhysX, Assimp, DXC, the CUDA toolkit and most middleware are C++. Binding C++ from Rust is painful; hosting it in a thin C++ shim and exposing C is not. |
| **C** | The public ABI (`mua_abi`), generated bindings, platform shims | C is the only ABI every language agrees on. The public surface is C precisely so that it is boring and stable. |
| **CUDA** | Reference compute kernels | The highest-performance path on NVIDIA hardware, and the clearest language for expressing data-parallel work. Always paired with a portable fallback (invariant I4). |
| **Make** | Top-level orchestration | The one tool present on every developer machine and every build box, that can sequence Cargo, CMake and scripts without becoming a build system itself. |

Not used, and why: no C# (adds a runtime and a toolchain for a scripting
problem we deferred), no Python in the runtime (fine for tools, never linked),
no new DSL (non-goal N3).

---

## Build architecture

**Make orchestrates. Cargo and CMake build.** Make never compiles a
translation unit itself; it is a task runner with dependency ordering. This is
deliberate — a Makefile that tries to be a C++ build system is how projects end
up with 4,000-line Makefiles nobody can change.

```
            Makefile  (orchestration, platform detection, task graph)
                 │
      ┌──────────┴───────────┐
      │                      │
   cargo                   cmake
   ├ core                  ├ native/platform   (C)
   ├ render               ├ native/cuda       (CUDA, optional)
   ├ gui                  └ native/vendor     (C++ third-party glue)
   └ tools                        │
      │                           │
      └───── links ───────────────┘
              via mua-sys (bindgen-generated, never hand-edited)
```

### Make targets

Every repository that builds anything exposes the same target names. A
contributor learns them once.

| Target | Does |
|--------|------|
| `make` / `make build` | Debug build of everything available on this machine |
| `make release` | Optimized build |
| `make test` | Unit and integration tests |
| `make bench` | Benchmarks, writing results to `target/bench/` |
| `make fmt` | Format — `cargo fmt` plus `clang-format` |
| `make lint` | `cargo clippy -D warnings`, `clang-tidy`, layering check |
| `make docs` | API documentation |
| `make audit` | Dependency and licence audit, secret scan |
| `make ci` | `fmt-check` + `lint` + `build` + `test` + `audit`. The gate. |
| `make clean` | Remove build outputs |
| `make doctor` | Report which toolchains and SDKs were found, and what each unlocks |

`make doctor` matters more than it looks: it is how goal G2 survives contact
with a machine that has no Vulkan SDK.

### Optionality is the default

The CUDA toolkit, the Vulkan SDK, the Metal toolchain and `clang-tidy` are all
**optional**. Absent, the corresponding features are compiled out and
`make doctor` says so in one line. The build never fails because of a missing
optional dependency — that rule is what makes NFR-01 achievable.

### Cross-compilation

Rust handles targets natively. The C/C++/CUDA side uses CMake toolchain files
checked into [`build`](https://github.com/MUAEngine/build), one per
`(os, arch, compiler)` triple, so a cross build is
`make TARGET=aarch64-linux-gnu`.

---

## The FFI boundary

This is the highest-risk seam in the project, so it has rules.

1. **`native` exposes C, never C++**, across the boundary. C++ exists inside
   `native` only.
2. **`mua-sys` is generated** from the C headers by `bindgen` during build.
   Checked-in bindings are a diff hazard and go stale silently.
3. **No `unsafe` escapes `mua-sys` consumers.** Each `-sys` crate has exactly
   one safe wrapper crate, and that wrapper is where every invariant is
   documented and asserted.
4. **Ownership crosses in one direction per type.** Each type is documented as
   Rust-owned or C-owned. Shared ownership across the boundary is banned.
5. **The ABI is versioned.** `mua_abi_version()` is checked on load; a
   mismatch is a clean error, never undefined behaviour.
6. **Panics do not cross.** Every `extern "C"` entry point wraps its body in
   `catch_unwind` and converts to an error code. A panic unwinding into C is
   undefined behaviour.

---

## Toolchain versions

Pinned in [`build`](https://github.com/MUAEngine/build) and reported by
`make doctor`.

| Tool | Minimum | Pinned by |
|------|---------|-----------|
| Rust | 1.83 stable | `rust-toolchain.toml` |
| CMake | 3.25 | `CMakeLists.txt` |
| C++ standard | C++20 | toolchain file |
| C standard | C11 | toolchain file |
| CUDA | 12.0 | optional, detected |
| GNU Make | 4.2 | documented |

Stable Rust only. Nightly-only features are not worth an unreproducible build.
