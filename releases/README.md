<!--
  SPDX-License-Identifier: MIT
  Copyright (c) 2026 Maifee Ul Asad
-->

# Release notes

> Author: **Maifee Ul Asad** · License: **MIT**

Versions are date-based, `YYYY.MM.PATCH`. See
[versioning](../process/versioning.md) and
[ADR-0004](../adr/0004-calver-release-scheme.md).

Because the version does not encode compatibility, **release notes are the only
place compatibility is communicated.** Every release therefore carries a
`Breaking` section, present even when empty, so its absence is never ambiguous.

| Version | Date | Milestone |
|---------|------|-----------|
| [2026.12.0](2026.12.0.md) | 2026-12-27 | Foundation |

## Unreleased — toward `2027.01.0`

Recorded here rather than folded back into `2026.12.0`, because that tag is
already pushed and a release's notes are a record of what shipped, not of what
we wish had shipped.

### Fixed — `build`

- `bump-version.sh` matched `:=` only when followed by a space, so an empty
  `MUA_VERSION_PRE` line was never updated and the pre-release suffix was
  silently dropped.
- The repository did not define `fmt-check` or `test`, which the installed
  pre-push hook invokes — pushes from `build` itself would have failed. It now
  exposes the full standard target set, as documented.

### Fixed — `secrets`

- `make ci` required `age` to be installed, so the one check that matters most
  — scanning for leaked plaintext — could not run on a machine that cannot
  decrypt. `ci` is now `fmt-check` + `audit`, and `doctor` reports rather than
  failing.
- `doctor` aborted under `set -o pipefail` when the recipients glob matched
  nothing.
