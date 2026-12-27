<!--
  SPDX-License-Identifier: MIT
  Copyright (c) 2026 Maifee Ul Asad
-->

# Release process

| Field | Value |
|-------|-------|
| Author | Maifee Ul Asad |
| Status | Accepted |
| Date | 2026-12-27 |
| License | MIT |

Releases are cut on a calendar. **Scope moves; the date does not.** A feature
that is not ready is cut from the release.

Because there is no hosted CI ([ADR-0005](../adr/0005-no-github-actions-local-ci.md)),
this checklist is the compensating control for risk R5. It is not paperwork —
it is the only place tier-1 platform coverage is verified at all.

---

## Cadence

Monthly where there is something to release; a month with nothing worth
shipping is skipped rather than padded. Milestone releases follow the
[roadmap](../analysis/08-roadmap.md).

---

## Checklist

Run in order. Record the outcome in `docs/releases/<version>.md`.

### 1 — Freeze
- [ ] Announce the freeze; no feature merges until the tag
- [ ] Confirm every merged change conforms to an accepted ADR

### 2 — Verify, per tier-1 platform
Each platform verified by someone who ran it, with the machine recorded.

| Platform | `make ci` | `make bench` | Samples | Verified by | Machine |
|----------|-----------|--------------|---------|-------------|---------|
| Linux x86-64 | | | | | |
| Windows x86-64 | | | | | |
| macOS arm64 | | | | | |

- [ ] All three rows complete. **An incomplete row blocks the release.**
- [ ] `make doctor` output recorded for each, so it is clear which optional
      features were actually exercised
- [ ] Headless build passes (NFR-12)
- [ ] Clean-checkout timing measured against NFR-01 (10 minutes)

### 3 — Benchmarks
- [ ] `make bench` results committed to `samples/benchmarks/<version>/`
- [ ] Compared against the previous release; any regression over 5 % is either
      explained in the notes or blocks the release
- [ ] Every budget in the [performance model](../analysis/06-performance-model.md)
      either met, or its miss documented

### 4 — Audit
- [ ] `make audit` clean in every repository
- [ ] Dependency licences reviewed; no copyleft in a linked dependency
- [ ] Secret scan clean across all repositories, public and private
- [ ] No `.github/workflows/` directory has appeared anywhere

### 5 — Documentation
- [ ] Release notes written, with `Breaking` present even if empty
- [ ] Roadmap updated: shipped milestone dated, next one re-planned against
      what was actually learned
- [ ] Risk register reviewed and rescored
- [ ] Document statuses and dates reviewed for staleness
- [ ] `make docs` clean, no broken internal links

### 6 — Version and tag
- [ ] `make bump VERSION=YYYY.MM.PATCH`
- [ ] Commit: `release: YYYY.MM.PATCH`
- [ ] Annotated tag `vYYYY.MM.PATCH` in every repository
- [ ] Push commits and tags
- [ ] `mua_abi_version()` incremented if, and only if, the ABI broke

### 7 — Publish
- [ ] GitHub release created against the tag in each repository, notes attached
- [ ] Release notes committed to `docs/releases/`
- [ ] Version set to the next `-dev`

---

## Hotfix

For a defect severe enough not to wait for the next monthly release:

1. Branch from the tag: `hotfix/YYYY.MM.PATCH+1`
2. Minimal fix plus a regression test. Nothing else rides along.
3. `make ci` on every tier-1 platform — the full matrix, not a shortcut
4. Tag as the next `PATCH` in the same month
5. Merge back to `main`

A hotfix that cannot be verified on all tier-1 platforms is not released; it
waits.

---

## Reproducibility

Every release must be rebuildable from its tag (NFR-08). That requires:

- `Cargo.lock` committed in every repository
- Toolchain versions pinned in `build/`
- No dependency on a mutable reference — no branch names, no floating tags
- The release notes recording the exact toolchain versions used
