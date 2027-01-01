---
title: "ADR-005: SHA-256 Self-Update Verification"
status: Accepted
date: 2027-01-01
tags:
  - adr
  - security
  - self-update
  - sha256
---

# ADR-005: SHA-256 Self-Update Verification

## Status
**Accepted**

## Context
`hscli self-update` automatically checks GitHub Releases (`github.com/gpfister/hs-coach-cli`) and replaces the running `hscli` executable on macOS and Windows. Replacing a local executable from a remote download without cryptographic integrity verification introduces supply-chain and corruption risks.

## Decision
Enforce mandatory **SHA-256 checksum verification** in `SelfUpdateUseCase` and `internal/adapter/github/`:
1. `release.yml` generates and publishes `checksums.txt` alongside all release binaries (`darwin/arm64`, `darwin/amd64`, `windows/amd64`).
2. `hscli self-update` downloads both the platform artifact and `checksums.txt`.
3. Before touching the active executable, `SelfUpdateUseCase` computes the SHA-256 digest of the downloaded artifact and verifies an exact match against `checksums.txt`.
4. Any mismatch or missing checksum aborts immediately with `ErrChecksumMismatch` and cleans up temporary files.
5. On Windows, verified binary replacement renames the running `.exe` to a `.old` backup before moving the new binary into place.

## Consequences
- **Positive**: Prevents corrupted or tampered binaries from replacing `hscli`; deterministic behavior verified by unit tests covering both match and mismatch paths.
- **Negative**: Releases must always include `checksums.txt` (enforced in `.github/workflows/release.yml`).
