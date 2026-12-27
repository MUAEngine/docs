<!--
  SPDX-License-Identifier: MIT
  Copyright (c) 2026 Maifee Ul Asad
-->

# Versioning

| Field | Value |
|-------|-------|
| Author | Maifee Ul Asad |
| Status | Accepted |
| Date | 2026-12-27 |
| License | MIT |

Decision and rationale: [ADR-0004](../adr/0004-calver-release-scheme.md).
This document is the operational detail.

---

## Format

```
YYYY . MM . PATCH
 │      │     └── zero-based counter within the month
 │      └──────── zero-padded month of release
 └─────────────── four-digit year
```

| Version | Meaning |
|---------|---------|
| `2026.12.0` | First release of December 2026 |
| `2027.01.0` | First release of January 2027 |
| `2027.01.1` | Second release that month, typically a fix |
| `2027.03.0` | First release of March 2027 |

Git tags are prefixed: `v2027.01.0`, annotated, signed where a key is
available.

## Scope of a version

**One version across all repositories.** They release together. There is no
per-repository version, and therefore no compatibility matrix for anyone to
maintain.

## What the version does not tell you

It does not tell you whether an upgrade is safe. That is deliberate — the
version encodes recency, not compatibility. Compatibility is communicated two
ways:

1. **Release notes** carry a `Breaking` section, present in every release even
   when empty, with migration steps when it is not.
2. **`mua_abi_version()`** is an independent integer, incremented only on a
   genuine ABI break. This is the signal a consumer can check mechanically, and
   it is checked at load time.

## Stability policy

| Period | Policy |
|--------|--------|
| Before `2027.01` | Everything may break without notice (non-goal N7) |
| `2027.01` – `2027.12` | Breaks are permitted but documented with migration steps |
| After `2027.12` | ABI breaks require an ADR; API breaks require release-note migration steps |

## Pre-release versions

`2027.01.0-rc.1` for release candidates, when one is needed. Tags, but not
announced as releases.

## In-development version

Between releases the version is the *next* planned one with a `-dev` suffix:
`2027.01.0-dev`. It is set in `build/version.mk`, read by Cargo and CMake, and
baked into `mua_version_string()` together with the commit hash — so a binary
can always identify exactly what it was built from.

## Changing the version

A single place: `build/version.mk`. `make version` prints it; `make bump`
sets it for the current month and updates every manifest that references it.
Hand-editing a manifest version is how repositories drift out of sync.
