<!--
  SPDX-License-Identifier: MIT
  Copyright (c) 2026 Maifee Ul Asad
-->

# Architecture decision records

> Author: **Maifee Ul Asad** · License: **MIT**

An ADR records a decision that is expensive to reverse, together with the
context that made it reasonable at the time.

**ADRs are append-only.** A decision that changes does not get edited — a new
ADR supersedes it, and the old one is marked `Superseded by ADR-NNNN` while
keeping its original text. The value of the corpus is that it preserves
reasoning that later turned out to be wrong.

## Index

| ID | Title | Status |
|----|-------|--------|
| [0001](0001-record-architecture-decisions.md) | Record architecture decisions | Accepted |
| [0002](0002-rust-first-core-with-c-abi.md) | Rust-first core behind a stable C ABI | Accepted |
| [0003](0003-polyrepo-layout.md) | Polyrepo layout under one organization | Accepted |
| [0004](0004-calver-release-scheme.md) | Date-based release versioning | Accepted |
| [0005](0005-no-github-actions-local-ci.md) | Local Make-driven CI, no hosted runners | Accepted |
| [0006](0006-ecs-core-with-oop-seams.md) | Data-oriented ECS core with object-oriented seams | Accepted · amended by [0009](0009-compile-time-polymorphism.md) |
| [0007](0007-rhi-and-backend-selection.md) | Own RHI abstraction over native graphics APIs | Accepted · amended by [0010](0010-configurable-backend-matrix.md) |
| [0008](0008-secrets-handling.md) | Secrets encrypted at rest in a private repository | Accepted |
| [0009](0009-compile-time-polymorphism.md) | Compile-time polymorphism as the default dispatch strategy | Accepted · amends 0006 |
| [0010](0010-configurable-backend-matrix.md) | Configurable backend matrix | Accepted · amends 0007 |
| [0011](0011-asset-import-scope.md) | Asset import scope, and no FBX | Accepted · amended by [0012](0012-asset-system-and-textures.md) |
| [0012](0012-asset-system-and-textures.md) | The asset system, and decoding textures | Accepted · amends 0011 · amended by [0013](0013-material-system.md) |
| [0013](0013-material-system.md) | Materials, and how a draw gets its texture | Accepted · amends 0012 |
| [0014](0014-cpu-skinning.md) | Skinning happens on the CPU, for now | Accepted |

## Writing a new one

Copy [`0000-template.md`](0000-template.md), take the next free number, and add
a row to the table above in the same commit.

## Statuses

| Status | Meaning |
|--------|---------|
| Proposed | Written, under discussion, not binding |
| Accepted | Binding. Code is expected to conform. |
| Superseded | Replaced by a later ADR, named in the header |
| Deprecated | No longer applies, with nothing replacing it |
