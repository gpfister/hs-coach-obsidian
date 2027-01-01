---
title: "ADR-015: OS-Native Code Signing & Self-Update Signature Verification"
status: Accepted
date: 2027-01-01
tags:
  - adr
  - security
  - code-signing
  - self-update
  - hs-coach-cli
---

# ADR-015: OS-Native Code Signing & Self-Update Signature Verification

## Status
**Accepted**

## Context
Per [[architecture/decisions/adr-005-sha256-self-update-verification|ADR-005]], `hscli self-update` verifies the SHA-256 checksum of downloaded release binaries against `checksums.txt` before replacing the running executable. However, SHA-256 alone only proves integrity against the accompanying `checksums.txt` file; it does not verify the cryptographic publisher signature of the executable itself.

Additionally, local developers building `hscli` on macOS and Windows lacked standardized `Makefile` targets (`generate-keys`, `sign`) for local self-signed code signing.

Two approaches were considered for binary signature verification:
1. **Custom Ed25519 keypair + `.sig` manifest**: Embed a public key in `hscli` and distribute `.sig` files alongside GitHub Releases.
2. **OS-Native Code Signing (`codesign` on macOS, Authenticode on Windows)**: Sign the binary itself using native OS tooling and verify the downloaded binary's embedded signature via OS-native verification (`codesign --verify --deep --strict` on macOS; `Get-AuthenticodeSignature` on Windows).

## Decision
Adopt **OS-Native Code Signing & Verification** instead of a custom Ed25519 scheme:

1. **Domain Port & Sentinel Error**:
   - Define `SignatureVerifier` (`VerifySignature(ctx context.Context, binaryPath string) error`) in `internal/domain/ports.go` and `ErrSignatureInvalid` in `internal/domain/errors.go`.
2. **OS-Native Verifier Adapter (`internal/adapter/github/signature_verifier.go`)**:
   - **macOS (`darwin`)**: Execute `codesign --verify --deep --strict <binaryPath>`.
   - **Windows (`windows`)**: Execute PowerShell `(Get-AuthenticodeSignature -FilePath '<path>').Status` and require `Valid`.
   - **Other OSes**: Fail fast with `domain.ErrSignatureInvalid`.
   - Inject `goos` and a command runner function so unit tests run deterministically offline.
3. **Self-Update Enforcement (`internal/usecase/self_update.go`)**:
   - In `SelfUpdateUseCase.Update`, invoke `signatureVerifier.VerifySignature(ctx, tmpBinPath)` **after** SHA-256 verification and **before** `binaryUpdater.ReplaceBinary`.
   - Any verification error aborts the update immediately, cleans up temporary files, and leaves the active binary untouched.
4. **Local Developer Signing Targets (`Makefile` & `.gitignore`)**:
   - `make generate-keys`: Generates a local self-signed code-signing certificate (macOS Keychain identity `HSCLI Local Dev Signing` via `openssl` + `security import`; Windows `.certs/hscli-dev.pfx` via PowerShell `New-SelfSignedCertificate`).
   - `make sign`: Signs `./bin/hscli` (`codesign --force --sign`) or `./bin/hscli.exe` (`signtool` / PowerShell `Set-AuthenticodeSignature`).
   - `.gitignore` excludes `.certs/`, `*.pfx`, `*.p12`, `*.key`, `*.pem`, `*.cer`, and `*.crt`.

## Consequences
- **Positive**:
  - Integrates directly with macOS Gatekeeper/`codesign` and Windows Authenticode trust models without introducing custom key management or extra `.sig` release artifacts.
  - Zero external Go cryptographic dependencies required; cleanly isolated behind `domain.SignatureVerifier`.
- **Negative**:
  - Verification relies on OS-native CLI tools (`codesign` on macOS, `powershell` on Windows).
  - Local self-signed certificates generated via `make generate-keys` are intended for local development and require explicit trust if used to test `self-update` end-to-end.

## Related
- [[features/hscli-reliability-signing|Feature: hscli Reliability, Log Path Flag, Code Signing & Test Isolation]]
- [[architecture/decisions/adr-005-sha256-self-update-verification|ADR-005: SHA-256 Self-Update Verification]]
- [[architecture/decisions/adr-001-clean-architecture|ADR-001: Clean Architecture Layering]]
