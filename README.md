<!--
  SPDX-License-Identifier: MIT
  Copyright (c) 2026 Maifee Ul Asad
-->

# MUA Engine — Documentation

> Author: **Maifee Ul Asad** · License: **MIT** · Status: **active**

This repository is the single source of truth for everything MUA Engine *is*,
*is not*, and *why*. Code lives elsewhere; the reasoning lives here.

MUA Engine is a cross-platform, high-performance game engine built in
**Rust, C++, C, CUDA and Make**, designed to be pleasant to work with rather
than merely powerful.

---

## Read this first

Newcomers should read in this order:

| # | Document | Why |
|---|----------|-----|
| 1 | [Executive summary](analysis/00-executive-summary.md) | What we are building, in one page |
| 2 | [Goals and non-goals](analysis/01-goals-and-non-goals.md) | The boundaries we committed to |
| 3 | [Prior art](analysis/02-prior-art.md) | What we learned from engines that already exist |
| 4 | [Requirements](analysis/03-requirements.md) | Functional and non-functional targets |
| 5 | [Architecture overview](analysis/04-architecture-overview.md) | How the pieces fit |
| 6 | [Language and build strategy](analysis/05-language-and-build-strategy.md) | Which language does which job, and how it all compiles |
| 7 | [Performance model](analysis/06-performance-model.md) | The budgets we hold ourselves to |
| 8 | [Risk register](analysis/07-risk-register.md) | What is most likely to kill this project |
| 9 | [Procedural generation](analysis/09-procedural-generation.md) | Why this is a programming-first engine, and what that guarantees |
| 10 | [Roadmap](analysis/08-roadmap.md) | Sequencing, in date-based milestones |
| 11 | [Game gap analysis](analysis/10-game-gap.md) | What four named games need that the engine does not have |

## Decision records

Every structural decision is recorded as an ADR and never silently rewritten.
A decision that changes gets a *new* ADR that supersedes the old one.

See the [ADR index](adr/README.md).

## Design and standards

- [Design system](design/design-system.md) — the API and UI design language
- [Coding standards](design/coding-standards.md)
- [Documentation standards](design/documentation-standards.md)

## Process

- [Versioning](process/versioning.md) — date-based (CalVer)
- [Release process](process/release-process.md)
- [Branching and commits](process/branching-and-commits.md)
- [Security policy](process/security.md)

## Releases

Date-based, `YYYY.MM.PATCH`. See the [release notes index](releases/README.md).
Current: **[2026.12.0 — Foundation](releases/2026.12.0.md)**.

## Glossary

Unfamiliar term? [Glossary](glossary.md).

---

## Repository map

MUA Engine is a polyrepo. Rationale: [ADR-0003](adr/0003-polyrepo-layout.md).

| Repository | Visibility | Contents |
|------------|------------|----------|
| [`docs`](https://github.com/MUAEngine/docs) | public | This repository — specs, ADRs, standards, process |
| [`study`](https://github.com/MUAEngine/study) | public | Prior-art teardowns of existing engines and GPU runtimes |
| [`core`](https://github.com/MUAEngine/core) | public | Engine core runtime — ECS, scheduler, math, memory, platform abstraction (Rust) |
| [`native`](https://github.com/MUAEngine/native) | public | C/C++/CUDA kernels, platform shims, the stable C ABI |
| [`render`](https://github.com/MUAEngine/render) | public | RHI abstraction and GPU backends |
| [`gui`](https://github.com/MUAEngine/gui) | public | Editor and immediate-mode UI toolkit |
| [`extensions`](https://github.com/MUAEngine/extensions) | public | Extension SDK and first-party plugins |
| [`physics`](https://github.com/MUAEngine/physics) | public | Collision detection and rigid-body dynamics, opt-in (risk R4) |
| [`audio`](https://github.com/MUAEngine/audio) | public | Real-time-safe mixer and spatialization |
| [`assets`](https://github.com/MUAEngine/assets) | public | Import — OBJ, MTL, glTF 2.0, PNG ([ADR-0011](adr/0011-asset-import-scope.md), [ADR-0012](adr/0012-asset-system-and-textures.md)) |
| [`scene`](https://github.com/MUAEngine/scene) | public | The scene — a transform hierarchy, and the pass that lowers it to flat draw items |
| [`app`](https://github.com/MUAEngine/app) | public | The application framework — window, input, timing, rendering and audio in one loop |
| [`editor`](https://github.com/MUAEngine/editor) | public | The scene editor — outliner, inspector, 3D viewport, undo |
| [`samples`](https://github.com/MUAEngine/samples) | public | Sample projects and benchmarks |
| [`build`](https://github.com/MUAEngine/build) | public | Make orchestration, CMake toolchains, local CI |
| `claude` | private | Agent configuration, memory, machine bootstrap |
| `secrets` | private | Encrypted secrets and key management |

Nothing secret, personal or credential-bearing belongs in a public repository.
See [security policy](process/security.md).
