<!--
  SPDX-License-Identifier: MIT
  Copyright (c) 2026 Maifee Ul Asad
-->

# ADR-0005: Local Make-driven CI, no hosted runners

| Field | Value |
|-------|-------|
| Author | Maifee Ul Asad |
| Status | Accepted |
| Date | 2026-12-27 |
| Supersedes | — |
| Superseded by | — |

## Context

GitHub Actions minutes are a metered resource. Compiling an engine across three
platforms, with LLVM, CUDA and three graphics backends, is among the most
minute-hungry workloads there is. The project does not currently have that
budget.

The constraint is a budget constraint. But it is worth separating the
constraint from the engineering question, because they have different answers:
*given* no hosted CI, what is the best verification story? And: is hosted CI
even the right default?

## Decision

**No GitHub Actions workflows in any repository.** No `.github/workflows/`
directory exists; adding one requires a new ADR.

Verification is `make ci`, runnable by anyone, in every repository that builds
anything:

```
make ci  ≡  fmt-check + lint + build + test + audit
```

Supporting rules:

1. **`make ci` must be fast enough to run habitually.** Target: under two
   minutes incrementally on the baseline machine. If it is slower than that,
   people stop running it and the whole scheme collapses.
2. A **pre-push git hook** (installed by `make hooks`, not mandatory) runs
   `fmt-check` and `test`. `make audit` additionally runs a staged-content
   secret scan — the one check whose failure is irreversible (R8).
3. **`make doctor`** reports which toolchains were found and which checks are
   therefore being skipped, so a partial `make ci` is never mistaken for a
   complete one.
4. The [release process](../process/release-process.md) requires explicit,
   recorded verification on each tier-1 platform before a tag is cut. This is
   the compensating control for the absence of a per-commit matrix.
5. Any check added to `make ci` must also work offline after the first
   dependency fetch.

## Alternatives considered

| Alternative | Why rejected |
|-------------|--------------|
| GitHub Actions on the free tier | The free allowance does not survive a multi-platform native build matrix; it would be exhausted within days and then block pushes. |
| Self-hosted runner on the development machine | Equivalent to `make ci` but with a daemon, a token, and a network-exposed attack surface. Strictly worse. |
| A different hosted provider | Same cost problem, plus a second platform to learn. |
| Actions limited to lint and format only | Cheap, and tempting. Rejected because a green badge that checks only formatting is worse than no badge — it implies verification that did not occur. |
| Nightly cron workflow | Still consumes minutes, and gives slow feedback on a project whose main risk is scope, not regression rate. |

## Consequences

### Positive
- Verification is reproducible on a developer's own machine, which is a
  genuinely better engineering property than a remote black box. A failing
  check can be debugged directly.
- No vendor dependency in the critical path.
- Works fully offline, and works identically for any contributor.
- Forces `make ci` to stay fast, which is good discipline regardless of budget.

### Negative
- **This is the project's weakest control, and it is weak in a specific way:
  nobody can break a platform they do not own and find out.** A Linux
  contributor cannot discover they broke macOS. Recorded as risk R5.
- No automatic verification on pull requests from outside contributors; their
  changes must be checked by a maintainer locally.
- No enforcement. `make ci` is a convention, and conventions decay.
- No historical record of which commits passed which checks.

### Neutral
- The repositories have no status badges. Accurate, if unfashionable.

## Revisiting

Reopen when either becomes true:

1. Hosted CI minutes become available — through sponsorship, a paid plan, or a
   free tier for public repositories that covers a native build matrix. The
   first workflow to add is the **tier-1 platform matrix**, because that is
   precisely the gap local CI cannot close; lint and format should stay local
   since they are already covered.
2. The project gains contributors on platforms the maintainer cannot test. At
   that point the cost of R5 rises sharply and may justify paying for runners
   directly.

Note that revisiting this does not mean deleting `make ci`. Local and hosted
verification should run the same targets; a hosted workflow would call
`make ci`, not reimplement it.
