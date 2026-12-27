<!--
  SPDX-License-Identifier: MIT
  Copyright (c) 2026 Maifee Ul Asad
-->

# Coding standards

| Field | Value |
|-------|-------|
| Author | Maifee Ul Asad |
| Status | Accepted |
| Date | 2026-12-27 |
| License | MIT |

Formatting is automated and not discussed. What follows is what a formatter
cannot check.

---

## Universal

### Every source file begins with this header

Rust, C, C++, CUDA:

```c
// SPDX-License-Identifier: MIT
// Copyright (c) 2026 Maifee Ul Asad
//
// Author: Maifee Ul Asad
```

Make, shell, Python, TOML:

```make
# SPDX-License-Identifier: MIT
# Copyright (c) 2026 Maifee Ul Asad
#
# Author: Maifee Ul Asad
```

Markdown uses an HTML comment with the first two lines.

A file adapted from third-party work adds, below the header, the upstream
project, its URL, its licence and what was taken. Ideas need no attribution in
the source file; code does.

### Comments explain why
The code says what. A comment that restates the code is noise and is removed in
review. Comments that earn their place: an invariant, a non-obvious
performance reason, a citation, a deliberate deviation.

```rust
// Deferred: applying this immediately would move the row mid-iteration and
// invalidate the caller's span. See ADR-0006, point 5.
```

### No commented-out code
Git remembers. Delete it.

### `TODO` has an owner and a reference
`// TODO(maifee): resolve once ADR-0012 lands` — bare `TODO` is rejected.

---

## Rust

### Lints, enforced at crate root
```rust
#![deny(missing_docs)]
#![deny(rust_2018_idioms)]
#![warn(clippy::pedantic)]
#![forbid(unsafe_code)]   // except in the audited list below
```

`make lint` runs `cargo clippy -- -D warnings`. Warnings are errors; a
suppressed lint carries a comment saying why.

### `unsafe` is confined and audited
Permitted only in: `-sys` crate consumers, allocator implementations, SIMD
intrinsics wrappers, and `extern "C"` entry points. Each crate that permits it
lists its `unsafe` modules in its README. Every `unsafe` block carries a
`// SAFETY:` comment stating the invariant that makes it sound — no exceptions,
and a missing one fails review.

### Error handling
- Libraries define error enums with `thiserror`. No `anyhow` in a library.
- Binaries may use `anyhow`.
- `unwrap()` and `expect()` are forbidden outside tests. In tests, `expect()`
  with a message.
- Panics are programmer error only (P3).

### Performance rules in code
- No allocation in the frame loop. Arenas reserved at startup, reset per frame.
- `#[inline]` only with a measured reason, cited in a comment.
- Hot structs assert their size:
  ```rust
  const _: () = assert!(size_of::<Transform>() == 64);
  ```
- Hot structs document their access pattern in the type's doc comment. The
  FluidX3D lesson: a struct that silently grows past a cache line is a
  regression no profiler attributes correctly.
- `Vec::with_capacity` wherever the size is knowable.
- Benchmark before claiming. A performance claim without a `bench-*` citation
  is removed in review.

### Tests
- Unit tests beside the code in `mod tests`.
- Integration tests in `tests/`.
- Doctests on every public item that has a usage worth showing; they compile
  and run, which is how documentation stays true (R7).
- A bug fix lands with a regression test reproducing it.

---

## C and C++

### Standards
C11 and C++20. `.clang-format` and `.clang-tidy` are checked in at each
repository root and enforced by `make fmt` and `make lint`.

### C++ is confined to `native`
C++ types never cross a repository boundary. Exported headers are C.

### Rules
- RAII for everything. No manual `new`/`delete`; no owning raw pointers.
- `const` by default, on parameters, methods and locals.
- No exceptions across the ABI boundary; `native` compiles with exceptions
  enabled internally but every exported function catches.
- No macros where a `constexpr` or an inline function works. Exception: include
  guards, for which `#pragma once` is used instead.
- Headers in `include/` are C and self-contained — each compiles alone.
- Explicitly sized integers (`int32_t`, not `int`) in anything crossing the
  boundary or stored in a file.

### CUDA
- Kernels named `mua_k_<name>`; host wrappers in C++, exposed through C.
- Every kernel documents its launch configuration assumptions and its
  occupancy target in a comment.
- Every CUDA error is checked. A silently ignored `cudaError_t` is a defect.
- **Every kernel has a portable equivalent** (invariant I4), and a parity test
  asserting they agree within a documented tolerance. A kernel without one does
  not merge.

---

## Make

- Targets are `.PHONY` unless they name a real file.
- Every repository exposes the same target names — see the
  [language and build strategy](../analysis/05-language-and-build-strategy.md).
- Make orchestrates; it never compiles a translation unit itself.
- Every target has a `## comment` so `make help` is generated, not maintained.
- No recursive make across repositories.
- A missing *optional* toolchain never fails the build; it removes a feature
  and is reported by `make doctor`.

---

## Shell

`#!/usr/bin/env bash` plus `set -euo pipefail`. `shellcheck` clean. Quote every
expansion. Scripts over 100 lines are a sign the logic belongs in Rust.

---

## Review checklist

A change is not approved until all of these hold:

- [ ] Header present, author `Maifee Ul Asad`, SPDX line present
- [ ] Third-party derivation cited in-file, if any
- [ ] `make ci` passes locally
- [ ] Public items documented; doctests where useful
- [ ] `// SAFETY:` on every `unsafe` block
- [ ] Hot structs assert size and document access pattern
- [ ] Benchmark present for a new subsystem (NFR-11)
- [ ] Performance claims cite a benchmark
- [ ] CUDA kernel has a portable equivalent and a parity test
- [ ] Conforms to accepted ADRs, or adds a new one
- [ ] Layering respected — no upward dependency
- [ ] Trade-offs stated in the documentation, not only benefits
- [ ] No secret, credential, token or personal data added
