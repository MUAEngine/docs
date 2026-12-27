<!--
  SPDX-License-Identifier: MIT
  Copyright (c) 2026 Maifee Ul Asad
-->

# Security policy

| Field | Value |
|-------|-------|
| Author | Maifee Ul Asad |
| Status | Accepted |
| Date | 2026-12-27 |
| License | MIT |

Decision and rationale: [ADR-0008](../adr/0008-secrets-handling.md).

---

## What must never enter a public repository

Goal G8 and NFR-07, stated concretely:

- Credentials of any kind — passwords, API keys, tokens, connection strings
- Private keys, certificates, keystores, signing material
- Personal data — addresses, phone numbers, identifiers. A commit email is
  acceptable; anything beyond it is not
- Internal hostnames, IP addresses, or non-public endpoints
- Third-party SDKs under NDA (which is why consoles are non-goal N2)
- Proprietary or non-redistributable assets
- Customer or user data of any kind

## Where secrets live

Only in `MUAEngine/secrets`, which is private **and** encrypted at rest. Both
layers, always — private visibility alone is one accidental toggle away from
exposure.

Public repositories contain `.example` files with placeholder values, and never
a real value. The private `claude` repository references secrets by name and
embeds none.

## Mechanism

`age` for file encryption, SOPS where a structured format benefits from
per-field encryption.

- Recipient **public** keys are committed to `secrets/recipients/`.
- The master **private** key is never in any repository. It is held offline,
  and its out-of-band backup is the weakest point of this design — stated
  plainly so it is not forgotten.
- Rotating a recipient means re-encrypting every file for the new set.

## Prevention

| Control | Where |
|---------|-------|
| `.gitignore` covering `*.key`, `*.pem`, `.env`, `*.p12`, `id_*`, `secrets.*` | Every repository |
| Secret scan over staged content | `make audit`, pre-push hook |
| Release audit step | [Release process](release-process.md), step 4 |
| Review checklist item | [Coding standards](../design/coding-standards.md) |

None of these is sufficient alone. The scan is a backstop against mistakes, not
a control to rely on.

## If a secret is committed

**Assume it is compromised from the moment it was pushed.** Git history is
distributed; a force-push does not recall what others have already fetched, and
platform caches may retain unreferenced objects. This is why R8 is scored at
maximum impact.

In order, and the order matters:

1. **Rotate the credential immediately.** Before anything else. Before telling
   anyone, before cleaning history. An un-rotated secret in a cleaned history is
   still a live secret.
2. **Verify the rotation worked** — confirm the old value is rejected.
3. **Check for use** — review access logs for the exposed window.
4. *Then* clean history, with `git filter-repo`, and force-push.
5. Ask the platform to purge cached views of the affected commits.
6. Record the incident in `secrets/INCIDENTS.md`: what, when, exposure window,
   rotation time, what changed so it cannot recur.

Cleaning history without rotating is the common mistake. It produces the
appearance of a fix and leaves a live credential in the hands of anyone who
cloned.

## Reporting a vulnerability

Email **maifeeulasad@gmail.com**. Do not open a public issue for a security
defect.

Expect: acknowledgement within 72 hours, an assessment within 7 days, and
credit in the release notes unless you prefer otherwise.

## Scope

MUA Engine is pre-release software (non-goal N7) and carries no security
guarantees. It is not audited and should not be deployed anywhere a compromise
would matter. This statement will be replaced with a real supported-version
table once there is something to support.

## Dependencies

- `cargo audit` and a licence check run under `make audit`.
- Dependencies are pinned by lockfile; lockfiles are committed.
- A dependency with an unmaintained advisory is replaced or vendored, not
  ignored.
- No dependency on a mutable git reference (NFR-08).
