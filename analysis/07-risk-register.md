<!--
  SPDX-License-Identifier: MIT
  Copyright (c) 2026 Maifee Ul Asad
-->

# Risk register

| Field | Value |
|-------|-------|
| Author | Maifee Ul Asad |
| Status | Living document |
| Date | 2026-12-27 |
| License | MIT |

Scored as **likelihood × impact**, each 1–5. Reviewed at every release.

---

## R1 — Scope exceeds available effort · 5 × 5 = 25 · **critical**

The single most likely cause of failure. Game engines are among the largest
software artifacts there are; commercial ones represent hundreds of
engineer-years. This project does not have that.

**Honest statement:** at the current staffing, a feature-complete engine is not
reachable. A *good, narrow, genuinely useful* engine is.

**Mitigation**
- Non-goals (N1–N8) are enforced, not aspirational.
- Vertical slices over horizontal layers: one thing working end to end beats
  five subsystems at 60%.
- Every milestone ends in something runnable. A milestone that produces only
  infrastructure is a failed milestone.
- Dependencies are preferred over implementations wherever the dependency is
  MIT or Apache-2.0 and the subsystem is not a differentiator.

---

## R2 — Five-language complexity tax · 4 × 4 = 16 · **high**

Rust + C++ + C + CUDA + Make means five toolchains, five failure modes, and an
FFI boundary that is the natural home of every memory bug the Rust core was
supposed to eliminate.

**Mitigation**
- Strict FFI rules (see [language strategy](05-language-and-build-strategy.md)):
  generated bindings, one safe wrapper per `-sys` crate, one-directional
  ownership, `catch_unwind` at every boundary.
- The boundary is deliberately narrow — the C ABI surface is a reviewable size,
  and growth in it is treated as a cost.
- CUDA and vendor SDKs are optional; the default build touches two toolchains,
  not five.
- `make doctor` turns toolchain problems into messages instead of mysteries.

---

## R3 — Three GPU backends is more work than it looks · 4 × 4 = 16 · **high**

Vulkan, Metal and D3D12 differ in descriptor models, resource lifetime rules,
synchronization and shader bytecode. Writing one is hard; keeping three at
parity is a permanent cost.

**Mitigation**
- Backends are feature-gated and independently absent (the ezEngine pattern).
- Vulkan first and alone through the first milestone. Metal and D3D12 begin
  only once the RHI has been proven against real workloads and is unlikely to
  churn.
- Invariant I4 is checked at review: no feature lands that cannot be expressed
  on all three.
- A `null` backend exists so core and tooling are testable headless (NFR-12).

---

## R4 — No physics answer · 4 × 4 = 16 · **high**

The prior-art survey produced no permissively licensed, GPU-friendly physics
core. PhysX is Nvidia-controlled and C++-heavy. Jolt and Rapier are credible but
CPU-oriented. Writing one is a multi-year project by itself.

**Mitigation**
- Physics is *out* of the first milestone entirely. No budget, no API.
- Collision detection and rigid bodies are designed as an **extension**, not as
  core, so the choice can change without touching the engine.
- Decision deferred to a dedicated ADR once there is a renderer worth putting
  physics in front of.

---

## R5 — No hosted CI means regressions ship · 3 × 4 = 12 · **medium-high**

`make ci` only catches what someone actually runs. A contributor on Linux
cannot break macOS and find out.

**Mitigation**
- `make ci` is fast enough to run habitually, and is the documented gate.
- A local pre-push git hook runs `fmt-check` and `test`.
- Release process requires explicit tier-1 verification before a tag; a release
  without it is not cut.
- Reconsider when credits allow: [ADR-0005](../adr/0005-no-github-actions-local-ci.md)
  records this as reversible, with the exact trigger for revisiting.

---

## R6 — Performance targets prove unreachable · 3 × 3 = 9 · **medium**

The budgets in the [performance model](06-performance-model.md) were set from
reasoning and prior art, not from measurement on this codebase. Some are
probably wrong.

**Mitigation**
- Benchmarks exist before features, so a wrong budget is discovered in week one
  rather than year one.
- Revising a budget is legitimate; doing so quietly is not. Every change cites
  the measurement that forced it.

---

## R7 — Documentation drifts from the code · 3 × 3 = 9 · **medium**

A documentation-first project whose documentation goes stale is worse than one
that never promised it — the documentation becomes actively misleading.

**Mitigation**
- Docs land in the same commit as the code.
- `#![deny(missing_docs)]` makes undocumented public API a build failure.
- Code examples in documentation are compiled and run as doctests.
- Every document carries a status field and a date, so a stale document is
  visibly stale.

---

## R8 — Secret leaked into a public repository · 2 × 5 = 10 · **medium**

Low likelihood, severe and partly irreversible impact: a pushed secret must be
treated as compromised even after a force-push.

**Mitigation**
- Secrets live only in the private `secrets` repository, encrypted at rest.
- No plaintext secret is committed anywhere, including private repositories.
- A pre-push scan runs against staged content.
- [Security policy](../process/security.md) defines the rotation procedure,
  which assumes the secret is already public.

---

## R9 — Single maintainer, no bus factor · 4 × 3 = 12 · **medium-high**

Everything is in one person's head and one person's account.

**Mitigation**
- The ADR corpus exists substantially for this reason: it is the externalized
  version of that head.
- The `claude` repository makes a development machine reproducible from a
  clone, so the environment is not a single point of failure either.
- MIT licensing means the work remains usable by others regardless.

---

## R10 — Abstractions chosen too early · 3 × 3 = 9 · **medium**

The frame graph, the RHI and the compute abstraction are all being designed
before there is a workload to validate them against. This is the classic way
engine projects acquire an architecture that fights them.

**Mitigation**
- First milestone is a vertical slice whose explicit purpose is to put load on
  these abstractions early.
- ADRs are cheap to supersede, and non-goal N7 reserves the right to break
  everything before `2027.01`.
- Prefer deleting an abstraction to generalizing it.

---

## Summary

| ID | Risk | Score | Band |
|----|------|-------|------|
| R1 | Scope exceeds effort | 25 | critical |
| R2 | Five-language tax | 16 | high |
| R3 | Three GPU backends | 16 | high |
| R4 | No physics answer | 16 | high |
| R5 | No hosted CI | 12 | medium-high |
| R9 | Single maintainer | 12 | medium-high |
| R8 | Secret leak | 10 | medium |
| R6 | Performance unreachable | 9 | medium |
| R7 | Documentation drift | 9 | medium |
| R10 | Premature abstraction | 9 | medium |
