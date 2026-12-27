<!--
  SPDX-License-Identifier: MIT
  Copyright (c) 2026 Maifee Ul Asad
-->

# ADR-0008: Secrets encrypted at rest in a private repository

| Field | Value |
|-------|-------|
| Author | Maifee Ul Asad |
| Status | Accepted |
| Date | 2026-12-27 |
| Supersedes | — |
| Superseded by | — |

## Context

The project needs somewhere for credentials — signing keys, registry tokens,
and whatever a release pipeline eventually requires — and needs a development
machine to be reproducible from a clone (the purpose of the `claude`
repository).

Two hard constraints:

- Nothing secret may appear in a public repository (G8, NFR-07).
- A secret that is pushed must be treated as compromised, permanently. Git
  history is distributed; a force-push does not recall what others fetched,
  and platform caches may retain it. This makes R8 partly irreversible, which
  is why it is scored at impact 5 despite low likelihood.

A private repository alone is insufficient. Private is an access-control
setting, and access-control settings get changed by accident — a repository
flipped to public, a collaborator added, an account compromised. Any of those
would expose every plaintext secret in history at once.

## Decision

1. **Secrets live only in `MUAEngine/secrets`, which is private.**
2. **Secrets are encrypted at rest, inside that private repository.** Private
   visibility is the second layer, never the only one. Defence in depth: either
   layer failing alone exposes nothing.
3. **No plaintext secret is committed anywhere**, including private
   repositories. The repository contains ciphertext and `.example` templates
   with placeholder values only.
4. **Encryption is `age` (via SOPS where structured formats help).** Rationale:
   small, auditable, modern, no key-server dependency, and no PGP web-of-trust
   complexity. Recipients are public keys checked into the repository; the
   private key never is.
5. **The master private key is never in any repository.** It is held offline by
   the maintainer, and its recovery procedure is documented in the `secrets`
   README — which is the one thing that genuinely cannot be reconstructed from
   a clone, and must therefore be backed up out of band.
6. **The `claude` repository is private but carries no secrets.** It holds
   configuration, memory and bootstrap scripts; anything secret it needs is
   referenced from `secrets` by name, never embedded.
7. **A secret scan runs against staged content** under `make audit`, and in the
   pre-push hook. It is a backstop against mistakes, not a control to rely on.
8. **Rotation assumes exposure.** The documented procedure for "a secret may
   have leaked" is to rotate it, not to rewrite history. History rewriting is
   performed as well, but only after rotation, and never instead of it.

## Alternatives considered

| Alternative | Why rejected |
|-------------|--------------|
| Plaintext in a private repository | One visibility toggle or one compromised account from total exposure. The failure is silent and irreversible. |
| `git-crypt` in a public repository | Ciphertext in public is an invitation and an offline-attack target, and key rotation means rewriting all history. |
| A hosted secret manager (Vault, cloud KMS) | Better for a team with infrastructure; for a solo project it adds a service dependency, a cost, and an availability requirement for the one thing needed during recovery. |
| GitHub Actions encrypted secrets | We do not use Actions (ADR-0005), and they are unreadable outside a workflow, so they cannot serve machine bootstrap. |
| Password manager only, nothing in git | Perfectly safe and not reproducible — defeats the purpose of `claude`. Used *alongside* this, for the master key. |
| PGP / `git-secret` | Works, but PGP key management is the part people get wrong. `age` exists because of exactly this. |

## Consequences

### Positive
- A single mistaken visibility change exposes ciphertext, not credentials.
- A new machine is provisioned from a clone plus one private key.
- Encrypted files are diffable at the file level, so changes are reviewable
  even though contents are not readable.
- Recipient public keys in the repository make it obvious who can decrypt what.

### Negative
- **The master private key is a single point of failure.** Lose it and the
  secrets are unrecoverable; leak it and the encryption is void. Its out-of-band
  backup is the weakest link in this design, and no amount of repository
  structure improves it.
- `age` must be installed before anything can be decrypted, which adds a step
  to bootstrap.
- Rotating a recipient requires re-encrypting every file for the new set.
- Encrypted content cannot be meaningfully reviewed in a diff.

### Neutral
- `secrets` is deliberately small. If it grows large, that is a signal that
  something belongs in `claude` or in configuration instead.

## Revisiting

Reopen if the project gains contributors who need shared access to live
credentials — at that point per-recipient key management becomes a real burden
and a hosted secret manager starts to earn its cost. Also reopen if automated
releases ever need secrets without a human present, since that changes the
threat model from "a laptop" to "an unattended process".
