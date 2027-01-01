---
title: "Bugfix: Fix LM Studio Embedding Model, Surface HTTP Error Bodies & Rebuild bin/hscli"
slug: fix-lmstudio-embedding-error-and-binary
status: merged
date: 2027-01-01
tags:
  - feature
  - bugfix
  - specification
  - plan
  - hs-coach-cli
  - lmstudio
  - embeddings
  - cli
---

# Bugfix: Fix LM Studio Embedding Model, Surface HTTP Error Bodies & Rebuild `bin/hscli` (`fix-lmstudio-embedding-error-and-binary`)

- **Status**: **Merged to `main`** (`hs-coach-cli` [PR #8](https://github.com/gpfister/hs-coach-cli/pull/8), merge commit `b5d8171`, verified commit `d61526d`; `bin/hscli` rebuilt & signed on `main` at `b5d8171`)
- **Target Repository**: `hs-coach-cli`
- **Approved Specification**: [specification.md](file:///Users/gpfister/.gemini/antigravity/brain/db792cab-3a5b-4485-b6fc-7bea495ca9ec/specification.md)
- **Approved Plan**: [plan.md](file:///Users/gpfister/.gemini/antigravity/brain/db792cab-3a5b-4485-b6fc-7bea495ca9ec/plan.md)
- **Code Review Artifact**: [review-fix-lmstudio-embedding-error-and-binary.md](file:///Users/gpfister/.gemini/antigravity/brain/db792cab-3a5b-4485-b6fc-7bea495ca9ec/review-fix-lmstudio-embedding-error-and-binary.md)
- **Related Investigation**: [[investigations/graph-indexing-status-400-and-stale-game-id|Investigation: Deferred Graph Indexing (status 400) & Stale Game ID]]
- **Related ADR**: [[architecture/decisions/adr-017-lmstudio-default-model-300m-and-error-surfacing|ADR-017: LM Studio text-embedding-embeddinggemma-300m Default & Bounded HTTP Error-Body Surfacing]]
- **Design Resources**: `N/A — Non-UI task`
- **Local Deployment**: Not Required (standalone Go CLI binary built and signed via `make all`)

---

## 1. Summary & Problem Motivation

During `hscli monitor`, completing a live Hearthstone match emitted the following warning and deferred LadyBugDB graph/vector indexing:

```text
Warning: graph indexing deferred for live-1798829669833424000-1: embedding service unavailable: status 400
```

Root-cause investigation ([[investigations/graph-indexing-status-400-and-stale-game-id]]) identified two distinct issues:
1. **Stale Default Embedding Model & Opaque HTTP Error Handling**:
   - `lmstudio.DefaultModel` in [`internal/adapter/lmstudio/client.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/adapter/lmstudio/client.go#L22-L23) defaulted to `"text-embedding-embeddinggemma-2"`, which fails to load in LM Studio (`HTTP 400`: `Failed to load model "text-embedding-embeddinggemma-2". Error: Error loading model.`).
   - `lmstudio.Client.Embed` and `lmstudio.Client.CheckModelAvailability` discarded `resp.Body` on non-200 HTTP responses, hiding the underlying LM Studio error message behind a bare `status <code>` error.
   - The confirmed embedding model to use as the default is `text-embedding-embeddinggemma-300m`.
2. **Stale Built Binary (`bin/hscli`)**:
   - Deterministic SHA-256 game IDs (`live-<hex24>`) were implemented in [`internal/adapter/logwatcher/parser.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/adapter/logwatcher/parser.go#L66-L71) and merged in PR #6 (`cc3b83d`), followed by PR #7 (`5609948`).
   - The local binary at [`bin/hscli`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/bin/hscli) was last built from commit `afcce95` (PR #5) and still emitted legacy `live-<unixnano>-<seq>` IDs.

---

## 2. Architecture & Error Extraction Flow

All changes remain strictly within `internal/adapter/lmstudio` (and any stale default references in `hs-coach-cli`), preserving Clean Architecture boundaries and `domain.ErrEmbeddingUnavailable` wrapping.

```mermaid
flowchart TD
    Resp["HTTP Response (status != 200)"] --> Limit["io.LimitReader(resp.Body, 512)"]
    Limit --> EmptyCheck{"Trimmed body empty\nor read error?"}
    EmptyCheck -- Yes --> BareErr["Wrap domain.ErrEmbeddingUnavailable\nwith status code only"]
    EmptyCheck -- No --> ParseJSON{"Valid JSON with\n'error' field?"}
    ParseJSON -- "String: {'error': '...'}" --> Detail["Use error string"]
    ParseJSON -- "Object: {'error': {'message': '...'}}" --> DetailObj["Use error.message"]
    ParseJSON -- "Non-JSON / malformed" --> RawFallback["Use trimmed raw text"]
    Detail --> WrapDetail["Wrap domain.ErrEmbeddingUnavailable:\nstatus <code>: <detail>"]
    DetailObj --> WrapDetail
    RawFallback --> WrapDetail
```

---

## 3. Functional & Non-Functional Requirements

### FR-1: Update Default Embedding Model to `text-embedding-embeddinggemma-300m`
- Update `lmstudio.DefaultModel` in `internal/adapter/lmstudio/client.go` from `"text-embedding-embeddinggemma-2"` to `"text-embedding-embeddinggemma-300m"`.
- Audit and update any other configuration defaults, CLI flags, TOML defaults, or documentation/tests in `hs-coach-cli` referencing `"text-embedding-embeddinggemma-2"`.
- Preserve `SetModel` / TOML config / `--embedding-model` override behavior.

### FR-2: Surface LM Studio HTTP Error Bodies in `lmstudio.Client`
- Introduce shared helper `extractErrorDetail(r io.Reader) string` with `maxErrorBodyBytes = 512` (`io.LimitReader(r, 512)`).
- Support both LM Studio string error payloads (`{"error": "..."}`) and OpenAI object error payloads (`{"error": {"message": "..."}}`), falling back to trimmed raw response text for non-JSON/malformed bodies.
- Apply `extractErrorDetail(resp.Body)` in both `Client.Embed` and `Client.CheckModelAvailability` on non-200 HTTP responses while preserving `errors.Is(err, domain.ErrEmbeddingUnavailable) == true`.

### FR-3: Unit Tests for Default Model & Error Body Extraction
- Update `TestClient_DefaultModel` and `TestClient_CheckModelAvailability_Success` in `internal/adapter/lmstudio/client_test.go` to expect `"text-embedding-embeddinggemma-300m"`.
- Add unit tests covering:
  - `Embed` non-200 with `{"error": "..."}` (LM Studio string error format).
  - `Embed` non-200 with `{"error": {"message": "..."}}` (OpenAI object error format).
  - `Embed` non-200 with plain-text body, empty body (no trailing `: `), and oversized body (>512 bytes) truncation.
  - `CheckModelAvailability` non-200 response surfacing error details alongside `domain.ErrEmbeddingUnavailable`.

### FR-4: Rebuild and Sign `bin/hscli`
- Run `make all` (`lint` → `test` → `build` → `sign`) in `hs-coach-cli/`.
- Verify `./bin/hscli version` reflects the updated build commit and `! strings ./bin/hscli | grep -q 'live-%d-%d'`.

### Non-Functional Requirements
- **Clean Architecture Compliance**: Zero inward dependency violations into `internal/domain` or `internal/usecase`.
- **Bounded Memory & Latency**: Error-body reading capped at 512 bytes via `io.LimitReader`.
- **Error Wrapping Compatibility**: Callers (`BackfillUseCase`, `hscli monitor`) retain deferred-indexing fallback via `errors.Is(err, domain.ErrEmbeddingUnavailable)`.
- **Licensing & Headers**: Retain `// Copyright (c) Greg PFISTER. FSL-1.1-MIT.` on all `.go` files.
- **Concurrency Safety**: Zero regressions under `go test -race ./...`.

---

## 4. Implementation Plan & Work Breakdown

| Repository | Branch | Worktree | Local Deployment |
| :--- | :--- | :--- | :--- |
| **`hs-coach-cli`** | `bugfix/fix-lmstudio-embedding-error-and-binary` | `hs-coach-cli/.worktrees/fix-lmstudio-embedding-error-and-binary` | Not Required |

1. **Step 1 — Isolated Worktree**: Create `.worktrees/fix-lmstudio-embedding-error-and-binary` on `bugfix/fix-lmstudio-embedding-error-and-binary` from `main`.
2. **Step 2 — `lmstudio.Client` Updates**: Update `DefaultModel`, add `maxErrorBodyBytes = 512` and `extractErrorDetail(r io.Reader) string`, and update non-200 error formatting in `Embed` and `CheckModelAvailability`.
3. **Step 3 — Unit Tests**: Update existing tests for `"text-embedding-embeddinggemma-300m"` and add error-body extraction tests in `internal/adapter/lmstudio/client_test.go`.
4. **Step 4 — Verification & Binary Rebuild**: Run `golangci-lint run`, `go test -v -race ./...`, `make all`, `./bin/hscli version`, and verify absence of `live-%d-%d` in `bin/hscli`.

> [!NOTE]
> Because `/bin/` is in `.gitignore`, `bin/hscli` is an untracked local build artifact. After merging `bugfix/fix-lmstudio-embedding-error-and-binary` to `main`, `make all` (or `make build sign`) was run in the primary `hs-coach-cli/` checkout (`hscli version b5d8171`).

---

## 5. Verifiable Acceptance Criteria

- [x] `lmstudio.DefaultModel == "text-embedding-embeddinggemma-300m"` and no stale references to `"text-embedding-embeddinggemma-2"` remain in `hs-coach-cli`.
- [x] `Embed` and `CheckModelAvailability` surface bounded HTTP error details while preserving `errors.Is(err, domain.ErrEmbeddingUnavailable)`.
- [x] `go test -v -race ./...` and `golangci-lint run` pass with zero errors.
- [x] `make all` produces a signed `bin/hscli` without `live-%d-%d` and with `./bin/hscli version` matching the build commit.

---

## 6. Verification & Review Summary

- **Verified Commit**: `d61526d` (`fix(lmstudio): update default embedding model and surface HTTP error details`)
- **Merged Commit (`main`)**: `b5d8171` (`Merge pull request #8 from gpfister/bugfix/fix-lmstudio-embedding-error-and-binary`)
- **Files Modified**: `internal/adapter/lmstudio/client.go`, `internal/adapter/lmstudio/client_test.go`
- **Checks Passed**:
  - `golangci-lint run`: `0 issues.`
  - `go test -v -race ./...`: All packages passed
  - `go test -v -count=1 -race ./internal/adapter/lmstudio/...`: All 9 top-level tests (and all subtests) passed
  - `./bin/hscli version`: `hscli version d61526d` (and `hscli version b5d8171` after merge on `main`)
  - `codesign -v ./bin/hscli`: Valid; `strings ./bin/hscli` contains no `live-%d-%d`
