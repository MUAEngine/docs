<!--
  SPDX-License-Identifier: MIT
  Copyright (c) 2026 Maifee Ul Asad
-->

# Contributing to MUA Engine

> Author: **Maifee Ul Asad** · License: **MIT**

This file governs every repository in the [MUAEngine](https://github.com/MUAEngine)
organization.

---

## Before you write code

1. Read the [goals and non-goals](analysis/01-goals-and-non-goals.md). A change
   that serves a non-goal will be declined regardless of its quality, until an
   ADR changes the non-goal.
2. Read the [ADR index](adr/README.md). Accepted ADRs are binding.
3. Read the [coding standards](design/coding-standards.md).

## The working rule

**Mini commits, pushed immediately.** One logical change per commit. If the
subject line needs an "and", it is two commits. See
[branching and commits](process/branching-and-commits.md).

## Before you push

```bash
make ci
```

There is no hosted CI ([ADR-0005](adr/0005-no-github-actions-local-ci.md)), so
this is the only gate. `make hooks` installs a pre-push hook that runs the
essential subset automatically.

## Requirements for any change

- [ ] Header on every file, author `Maifee Ul Asad`, SPDX line present
- [ ] `make ci` passes
- [ ] Public API documented; doctests where a usage is worth showing
- [ ] Documentation updated **in the same commit**, not a follow-up
- [ ] Benchmark present for a new subsystem (NFR-11)
- [ ] Performance claims cite the benchmark that produced them
- [ ] `// SAFETY:` on every `unsafe` block
- [ ] CUDA kernels have a portable equivalent and a parity test (invariant I4)
- [ ] Conforms to accepted ADRs, or adds one
- [ ] No secret, credential or personal data

## Changing a decision

Do not relitigate an ADR in review comments. Open a new ADR that states the new
position, what it costs, and what it supersedes. The old ADR keeps its original
text.

## Code from other projects

Permitted when the licence allows it. The file header must name the upstream
project, its URL, its licence, and what was taken. The commit body must say so
too.

Ideas need no in-file attribution — they are credited in the
[prior-art survey](analysis/02-prior-art.md). Code does.

## Authorship, licence and co-authorship

- Every file names **Maifee Ul Asad** as author.
- Everything is **MIT**.
- Contributions are accepted under MIT. By submitting, you agree your
  contribution is licensed that way.
- Assistance from an AI agent is attributed in a `Co-Authored-By` trailer. That
  is attribution of assistance, which is a separate claim from authorship of the
  work.

## Reporting

- Defects: open an issue in the relevant repository.
- Security defects: **do not open an issue.** See the
  [security policy](process/security.md).
- Questions about a decision: open an issue in `docs`.
