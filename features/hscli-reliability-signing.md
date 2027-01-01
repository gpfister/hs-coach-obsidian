---
title: "Feature: hscli Monitor Deduplication, Log Path Flag, Code Signing, Signature Verification & Test Isolation"
slug: hscli-reliability-signing
status: approved-for-merge
date: 2027-01-01
tags:
  - feature
  - specification
  - plan
  - hs-coach-cli
  - reliability
  - security
  - code-signing
  - logwatcher
---

# Feature: `hscli` Reliability, Log Path Flag, Code Signing & Test Isolation (`hscli-reliability-signing`)

- **Status**: **Approved for Merge** (`hs-coach-cli` `feature/hscli-reliability-signing` @ `027b7d9`; QA **PASS**)
- **Target Repository**: `hs-coach-cli` (worktree `.worktrees/hscli-reliability-signing`, branch `feature/hscli-reliability-signing`, base `main`)
- **Approved Specification**: [specification.md](file:///Users/gpfister/.gemini/antigravity/brain/2b155e98-b1c6-4b00-acb8-b32a601d3bb1/specification.md)
- **Approved Plan**: [plan.md](file:///Users/gpfister/.gemini/antigravity/brain/2b155e98-b1c6-4b00-acb8-b32a601d3bb1/plan.md)
- **Review Report**: [review-hscli-reliability-signing.md](file:///Users/gpfister/.gemini/antigravity/brain/2b155e98-b1c6-4b00-acb8-b32a601d3bb1/review-hscli-reliability-signing.md)
- **Related ADRs**:
  - [[architecture/decisions/adr-014-seek-to-eof-and-deterministic-game-deduplication|ADR-014: Seek-to-EOF Initial Attach & Deterministic Game Deduplication]]
  - [[architecture/decisions/adr-015-os-native-code-signing-and-signature-verification|ADR-015: OS-Native Code Signing & Self-Update Signature Verification]]
  - [[architecture/decisions/adr-005-sha256-self-update-verification|ADR-005: SHA-256 Self-Update Verification]]
- **Design Resources**: `N/A — Non-UI task`
- **Local Deployment**: Not Required (standalone Go CLI binary built via `make build`)

---

## 1. Summary & Motivation

This feature delivers five cohesive reliability, CLI ergonomics, build/release security, and test-isolation improvements to `hscli` in `hs-coach-cli`:

1. **Eliminate Past-Game Replay & Duplicate Recording (`hscli monitor`)**: `Watcher.Watch` previously started at `offset = 0` on existing `Power.log` files, replaying past games into the Bubble Tea TUI and `games.db`, while `match-<unixnano>` / `live-<unixnano>-<seq>` fallback IDs allowed duplicate rows. Initial attach now seeks to EOF in `O(1)`, new session folders still read from `offset = 0`, and missing `ReplayID`s use deterministic IDs with idempotent SQLite persistence.
2. **Standardize Monitor Log Path Flag**: Introduce `--hearthstone-log-path` on `hscli monitor` while keeping `--log-dir` as a hidden, deprecated backward-compatible alias.
3. **`Makefile` `info` Default Target**: Set `.DEFAULT_GOAL := info` so running `make` with no arguments prints self-documented targets.
4. **OS-Native Code Signing & Self-Update Verification**: Add `make generate-keys` and `make sign` for macOS (`codesign`) and Windows (Authenticode `.pfx` + `signtool`/PowerShell), and enforce `domain.SignatureVerifier` in `SelfUpdateUseCase.Update` after SHA-256 verification and before `ReplaceBinary`.
5. **Strict Offline Unit Test Isolation**: Audit all `*_test.go` files to ensure zero live network calls to LM Studio (`localhost:1234`) or external LLM endpoints.

---

## 2. Architecture & Runtime Flows

### 2.1 `Watcher.Watch` Initial Attach vs. New Session Folder

```mermaid
flowchart TD
    Start["Watcher.Watch(ctx)"] --> Init["initialAttachPending = true"]
    Init --> Poll["Poll for latest Hearthstone_*/Power.log"]
    Poll --> Found{"Power.log found?"}
    Found -- No --> ClearInit["initialAttachPending = false"] --> Wait["Wait poll interval / ctx.Done()"] --> Poll
    Found -- Yes --> Changed{"resolved != activeLogFile?"}
    Changed -- No --> Trunc{"info.Size() < offset?"}
    Trunc -- Yes --> ResetZero["offset = 0"] --> ReadLines["readNewLines()"]
    Trunc -- No --> ReadLines
    Changed -- Yes --> IsInitial{"initialAttachPending?"}
    IsInitial -- Yes --> SeekEOF["os.Stat -> offset = info.Size() (O(1) SeekEnd)"] --> ClearAfter["initialAttachPending = false"] --> ReadLines
    IsInitial -- No --> OffsetZero["offset = 0 (new session)"] --> ReadLines
    ReadLines --> Wait
```

### 2.2 `hscli self-update` Checksum + OS-Native Signature Verification

```mermaid
sequenceDiagram
    participant CLI as hscli self-update
    participant UC as SelfUpdateUseCase
    participant GH as GitHub ReleaseClient
    participant SV as OSSignatureVerifier (domain.SignatureVerifier)
    participant BU as BinaryUpdater

    CLI->>UC: Update(ctx)
    UC->>GH: Download binary -> tmpBinPath & checksums.txt
    UC->>UC: Verify SHA-256(tmpBinPath) == checksums.txt
    alt SHA-256 Mismatch
        UC-->>CLI: ErrChecksumMismatch (cleanup tmpDir)
    else SHA-256 Valid
        UC->>SV: VerifySignature(ctx, tmpBinPath)
        alt Darwin
            SV->>SV: codesign --verify --deep --strict tmpBinPath
        else Windows
            SV->>SV: PowerShell Get-AuthenticodeSignature Status == Valid
        end
        alt Signature Invalid / Missing
            SV-->>UC: domain.ErrSignatureInvalid
            UC-->>CLI: Abort without ReplaceBinary (cleanup tmpDir)
        else Signature Valid
            SV-->>UC: nil
            UC->>BU: ReplaceBinary(ctx, tmpBinPath)
            UC-->>CLI: Update succeeded
        end
    end
```

---

## 3. Functional & Non-Functional Requirements

### Functional Requirements
- **FR-1 (`hscli monitor` Deduplication)**:
  - **FR-1.1**: Initial attach to a pre-existing `Power.log` sets `offset = info.Size()` (`io.SeekEnd`) in `O(1)`.
  - **FR-1.2**: New `Hearthstone_*` session directories created after `Watch` starts read from `offset = 0`; truncation resets `offset = 0`.
  - **FR-1.3**: Deterministic game ID derivation via `DeterministicGameID` when `ReplayID=` is absent, plus idempotent `games.db` persistence (`INSERT OR IGNORE` / `ON CONFLICT`).
- **FR-2 (`--hearthstone-log-path` Flag)**:
  - **FR-2.1**: Primary flag `--hearthstone-log-path` defaulting to `deps.DefaultLogDir`.
  - **FR-2.2**: `--log-dir` retained as hidden/deprecated alias (`--hearthstone-log-path` takes precedence if both are provided).
- **FR-3 (`Makefile` `info` Default)**:
  - `.DEFAULT_GOAL := info` prints target descriptions from `##` comments.
- **FR-4 (`make generate-keys` & `make sign`)**:
  - macOS (`darwin`): `openssl` + `security import` Keychain identity `HSCLI Local Dev Signing` and `codesign --force --sign`.
  - Windows (`windows`): `New-SelfSignedCertificate` + `.certs/hscli-dev.pfx` and `signtool` / `Set-AuthenticodeSignature`.
  - `.gitignore` excludes `.certs/`, `*.pfx`, `*.p12`, `*.key`, `*.pem`, `*.cer`, `*.crt`.
- **FR-5 (`hscli self-update` Signature Verification)**:
  - `domain.SignatureVerifier` port and `domain.ErrSignatureInvalid` sentinel error.
  - `OSSignatureVerifier` in `internal/adapter/github/signature_verifier.go` wired in `cmd/hscli/main.go`.
  - Enforced in `SelfUpdateUseCase.Update` after SHA-256 verification and before `ReplaceBinary`.
- **FR-6 (Offline Unit Test Isolation)**:
  - Zero live network calls to `localhost:1234` or external LLM endpoints across all `*_test.go` files (`domain.EmbeddingClient` stubs or `httptest.NewServer`).
- **FR-7 (Clean Architecture & Licensing)**:
  - Strict inward-only Clean Architecture dependencies and `Copyright (c) Greg PFISTER. FSL-1.1-MIT.` headers on all modified/new files.

### Non-Functional Requirements
- **Latency**: Initial attach seek-to-EOF is `O(1)` via `os.Stat` without reading historical lines.
- **Concurrency & Safety**: `go test -race ./...` clean; `SelfUpdateUseCase.Update` never mutates the active binary on checksum or signature failure.
- **Cross-Platform**: Clean builds and offline tests on both `darwin` and `windows`.

---

## 4. Implementation & Verification (`hs-coach-cli`)

- **Branch & Commit**: `feature/hscli-reliability-signing` @ `027b7d9` (merge base `afcce95` on `main`; 17 files changed, 908 insertions, 52 deletions).
- **Implemented Files**:
  - [`internal/domain/errors.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/domain/errors.go) — Added `ErrSignatureInvalid` sentinel error.
  - [`internal/domain/ports.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/domain/ports.go) — Added `SignatureVerifier` interface.
  - [`internal/usecase/monitor.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/usecase/monitor.go) & [`monitor_test.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/usecase/monitor_test.go) — Deterministic `DeterministicGameID` fallback and duplicate-prevention test.
  - [`internal/usecase/self_update.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/usecase/self_update.go) & [`self_update_test.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/usecase/self_update_test.go) — Enforced `SignatureVerifier.VerifySignature` before `ReplaceBinary` with valid/invalid stubbed tests.
  - [`internal/adapter/logwatcher/watcher.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/adapter/logwatcher/watcher.go), [`parser.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/adapter/logwatcher/parser.go) & [`watcher_test.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/adapter/logwatcher/watcher_test.go) — Initial attach seek-to-EOF (`info.Size()`), new session read from `0`, SHA-256 deterministic `nextReplayID(seedLine)`, and unit tests.
  - [`internal/adapter/storage/sqlite/repository_test.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/adapter/storage/sqlite/repository_test.go) — Added idempotent `SaveGame` duplicate-assertion test.
  - [`internal/adapter/cli/monitor.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/adapter/cli/monitor.go) & [`monitor_test.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/adapter/cli/monitor_test.go) — Added `--hearthstone-log-path`, hidden/deprecated `--log-dir`, and CLI flag precedence tests.
  - [`internal/adapter/github/signature_verifier.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/adapter/github/signature_verifier.go) & [`signature_verifier_test.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/adapter/github/signature_verifier_test.go) — Implemented `OSSignatureVerifier` (`darwin` `codesign` / `windows` `Get-AuthenticodeSignature`) with offline mocked runner tests.
  - [`cmd/hscli/main.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/cmd/hscli/main.go) — Wired `github.NewOSSignatureVerifier(runtime.GOOS)` into `SelfUpdateUseCase`.
  - [`Makefile`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/Makefile) & [`.gitignore`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/.gitignore) — Set `.DEFAULT_GOAL := info`, added `info`, `generate-keys`, and `sign` targets, and excluded key/cert artifacts.
- **Verification Results**:
  - `make` (`info`): **PASS** (lists `info`, `build`, `test`, `lint`, `clean`, `generate-keys`, `sign`)
  - `make build`: **PASS** (built `bin/hscli`)
  - `./bin/hscli monitor --help`: **PASS** (shows `--hearthstone-log-path`, hides `--log-dir`)
  - `go test -count=1 -race ./...`: **PASS** (all packages offline; 0 `localhost:1234` references in `*_test.go`)
  - `golangci-lint run`: **PASS** (`0 issues.`)

---

## 5. Edge Cases & Mitigations

| Edge Case | Mitigation |
| :--- | :--- |
| Pre-existing `Power.log` with 100+ historical games | Initial attach seeks to `info.Size()` (`io.SeekEnd`); zero historical lines parsed or emitted. |
| New `Hearthstone_<timestamp>/Power.log` created while running | Initial attach already completed; new path read from `offset = 0`. |
| `Power.log` truncated in place (`info.Size() < offset`) | Resets `offset = 0` and reads new content. |
| `Power.log` lacks `ReplayID=` | `MonitorUseCase` derives deterministic ID via `DeterministicGameID`; `games.db` `SaveGame` is idempotent. |
| Both `--hearthstone-log-path` and `--log-dir` passed | `--hearthstone-log-path` takes precedence when explicitly set; `--log-dir` remains hidden/deprecated alias. |
| Valid SHA-256 but invalid/missing OS signature in `self-update` | `VerifySignature` returns `domain.ErrSignatureInvalid` before `ReplaceBinary`; temp files cleaned up, binary untouched. |
| Unit tests run without LM Studio on `localhost:1234` | All tests use `domain.EmbeddingClient` mocks or `httptest.NewServer`. |

---

## 6. Verifiable Acceptance Criteria

1. `Watcher.Watch` attached to a pre-existing `Power.log` emits **0** historical game events, while newly appended lines are emitted.
2. Creating a new `Hearthstone_*` directory with `Power.log` after `Watch` starts reads from `offset = 0`.
3. Processing identical match events twice (with or without `ReplayID`) produces the same deterministic `game_id` and **1** row in `games.db`.
4. `hscli monitor --help` shows `--hearthstone-log-path` and hides `--log-dir`; `--log-dir` still works for backward compatibility.
5. `make` runs `info` by default; `Makefile` defines `info`, `generate-keys`, and `sign`; `.gitignore` excludes cert/key artifacts.
6. `SelfUpdateUseCase.Update` invokes `SignatureVerifier.VerifySignature` after SHA-256 verification and aborts without calling `ReplaceBinary` on failure.
7. `go test -count=1 -race ./...` passes completely offline, and `golangci-lint run` passes with zero errors.
