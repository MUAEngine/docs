<!--
  SPDX-License-Identifier: MIT
  Copyright (c) 2026 Maifee Ul Asad
-->

# Branching and commits

| Field | Value |
|-------|-------|
| Author | Maifee Ul Asad |
| Status | Accepted |
| Date | 2026-12-27 |
| License | MIT |

---

## Working style

**Mini commits, pushed immediately.** Nothing of value stays only on a local
machine. This is a deliberate working rule, not a preference: with a single
maintainer (risk R9), an unpushed commit is a commit that does not exist.

A mini commit is one logical change — one document, one function, one fix. If
the subject line needs an "and", it is two commits.

Practical consequence: `main` will sometimes contain work in progress. That is
accepted, because before `2027.01` nothing depends on `main` being releasable
(non-goal N7). After the first milestone, work in progress moves to branches.

## Branches

| Branch | Purpose |
|--------|---------|
| `main` | Default. Mini commits land here directly. |
| `feat/<slug>` | Work too large or too unstable for `main` |
| `fix/<slug>` | Non-trivial fix needing review |
| `hotfix/<version>` | Branched from a release tag |

No long-lived develop branch. No release branches except hotfixes.

## Commit messages

Conventional Commits, because the format is parseable and the discipline of
naming a type forces a moment of thought about scope.

```
<type>(<scope>): <subject>

<body — why, not what>

<footer>
```

| Type | For |
|------|-----|
| `feat` | New capability |
| `fix` | Defect repair |
| `perf` | Performance change, with numbers in the body |
| `refactor` | Behaviour-preserving restructuring |
| `docs` | Documentation |
| `test` | Tests |
| `build` | Build system, toolchain, Make |
| `chore` | Everything else |
| `release` | Version bump and tag |

Scope is the crate, module or area: `core`, `rhi-vulkan`, `adr`, `analysis`.

Rules:
- Subject in the imperative, lowercase, no trailing period, 72 characters.
- The body explains **why**. The diff already shows what.
- A `perf` commit without numbers in the body is rejected.
- Reference the ADR a change conforms to, when it is not obvious.
- Breaking changes carry `BREAKING CHANGE:` in the footer.

Examples:

```
perf(core): pack Transform into one cache line

Splitting the rarely-read parent index into a separate component drops
Transform from 96 to 64 bytes. bench-ecs/transform_update: 4.1ms -> 2.6ms
for 1M entities. See performance model, memory budget.
```

```
feat(rhi): add null backend for headless testing

Required by NFR-12 so core and tooling can be tested without a GPU.
Conforms to ADR-0007.
```

## Co-authorship and attribution

Work produced with assistance is co-authored honestly:

```
Co-Authored-By: Claude Opus 5 <noreply@anthropic.com>
```

This is attribution of the assistance, and it is separate from authorship of
the work: every source file names **Maifee Ul Asad** as author, and the
copyright is his. Attribution in a trailer and authorship in a header are
different claims, and both are accurate.

## Code from elsewhere

Code adapted from another project carries, in the file header: the upstream
project, its URL, its licence, and what was taken. Also noted in the commit
body.

Ideas need no attribution in source. Code does. The distinction matters
legally and ethically, and the
[prior-art survey](../analysis/02-prior-art.md) is where ideas are credited.

## Pushing

- Push after every commit. `main` is the backup.
- Force-push to `main` only to remove a secret, and only *after* rotating it
  — see the [security policy](security.md).
- `make hooks` installs a pre-push hook running `fmt-check`, `test` and the
  secret scan. Not mandatory, strongly recommended.

## Pull requests

A solo maintainer does not need pull requests for mini commits and does not
pretend otherwise. PRs are used for: outside contributions, changes that need
discussion, and anything touching an ADR. A PR touching an ADR must say which
one, and whether it conforms or supersedes.
