---
title: "Feature: LM Studio Default Model Fix, --openai-api-url Flag & Startup Model Check"
slug: lmstudio-model-check
status: implemented
date: 2027-01-01
tags:
  - feature
  - specification
  - plan
  - hs-coach-cli
  - lmstudio
  - embeddings
  - cli
---

# Feature: LM Studio Default Model Fix, `--openai-api-url` Flag & Startup Model Check (`lmstudio-model-check`)

- **Status**: **Implemented & Reviewed** (Commit `ec7957b4b2ca487eb35e1ca367e708941fd8adf9` on `hs-coach-cli` `feature/lmstudio-model-check`; QA **PASS**)
- **Target Repository**: `hs-coach-cli` (`feature/lmstudio-model-check` branched from `main`)
- **Approved Specification**: [specification.md](file:///Users/gpfister/.gemini/antigravity/brain/f762dcd8-91d1-49d2-aaaa-75135eeebce4/specification.md)
- **Approved Plan**: [plan.md](file:///Users/gpfister/.gemini/antigravity/brain/c5cb8987-4465-436c-a570-d69e394f5f32/plan.md)
- **Review Report**: [review-lmstudio-model-check.md](file:///Users/gpfister/.gemini/antigravity/brain/28a635f8-6766-4e42-a1b1-02c106e1bbf6/review-lmstudio-model-check.md)
- **Design Resources**: `N/A — Non-UI task`
- **Local Deployment**: Not Required

---

## 1. Summary & Problem Motivation

`hscli` (`hs-coach-cli`) uses a local OpenAI-compatible LM Studio endpoint (`http://localhost:1234/v1`) via `internal/adapter/lmstudio` to generate 384-dimensional vector embeddings for Hearthstone cards and match telemetry. Previously:
1. `lmstudio.DefaultModel` was set to `"mlx-community/embeddinggemma-2-bf16"`, whereas the expected local model identifier is `"embeddinggemma-2"`.
2. The OpenAI-compatible base URL (`http://localhost:1234/v1`) was hardcoded in `cmd/hscli/main.go` via `lmstudio.NewClient("", "", nil)` with no CLI flag to override it at runtime.
3. Embedding-dependent commands (`hscli monitor` and `hscli update cards`) did not verify at startup whether the LM Studio endpoint was reachable or whether `"embeddinggemma-2"` was loaded/available, causing users to discover misconfigurations or missing models only later during background backfill.

This feature resolves all three issues while preserving **Go Clean Architecture** (`go-clean-architecture`) boundaries, **FSL-1.1-MIT** licensing, and offline-friendly behavior for non-embedding commands (`version`, `self-update`, `help`).

---

## 2. Architecture & Startup Flow

```mermaid
sequenceDiagram
    participant User as User / CLI
    participant Root as rootCmd (PersistentPreRun)
    participant LMS as lmstudio.Client
    participant Cmd as monitor / update cards

    User->>Root: hscli [--openai-api-url URL] <command>
    Root->>LMS: SetBaseURL(openAIAPIURL)
    Note over LMS: Trims whitespace & trailing "/";<br/>falls back to DefaultBaseURL if empty

    alt Command is monitor or update cards
        Cmd->>LMS: CheckModelAvailability(ctx) [2s timeout]
        LMS->>LMS: GET <baseURL>/models
        alt 200 OK & "embeddinggemma-2" in data[].id
            LMS-->>Cmd: nil (ready)
        else Unreachable / Timeout / Non-200 / Missing Model
            LMS-->>Cmd: error
            Cmd-->>User: Non-blocking warning/hint to stderr
        end
        Cmd->>Cmd: Continue normal execution (TUI / SQLite / backfill)
    else Command is version, self-update, or help
        Note over Cmd: Offline-friendly: skips /models check
    end
```

---

## 3. Functional & Non-Functional Requirements

### REQ-1: Fix Default Embedding Model Name
- Update `lmstudio.DefaultModel` in [`internal/adapter/lmstudio/client.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/adapter/lmstudio/client.go) from `"mlx-community/embeddinggemma-2-bf16"` to `"embeddinggemma-2"`.
- Ensure all embedding requests and unit tests referencing the default model use `"embeddinggemma-2"`.

### REQ-2: Add Global `--openai-api-url` CLI Option
- Add a persistent global string flag `--openai-api-url` on `rootCmd` in [`internal/adapter/cli/root.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/adapter/cli/root.go), defaulting to `"http://localhost:1234/v1"` (`lmstudio.DefaultBaseURL`).
- Propagate the resolved URL via `PersistentPreRun` to `deps.EmbedClient.SetBaseURL(openAIAPIURL)` (trimming trailing `/` characters consistently with `lmstudio.NewClient`) **before** any embedding-dependent command executes its startup check or backfill logic.

### REQ-3: Startup Model Availability Verification
- Query `GET <openai-api-url>/models` with a strict **`2 * time.Second`** context/HTTP timeout.
- Parse the OpenAI-compatible `/v1/models` JSON response (`{"data": [{"id": "..."}]}`) and verify `"embeddinggemma-2"` is present in `data[].id`.
- **Command Scope**: Execute at startup **only** for:
  - `hscli monitor` ([`internal/adapter/cli/monitor.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/adapter/cli/monitor.go))
  - `hscli update cards` ([`internal/adapter/cli/update.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/adapter/cli/update.go))
- Keep `hscli version`, `hscli self-update`, and `--help` / `help` offline-friendly (no `/models` HTTP request).
- **Failure Behavior (Non-Blocking)**: If unreachable, timed out, non-200 HTTP status, malformed JSON, or `"embeddinggemma-2"` missing, emit a clear warning/hint to `stderr` (`cmd.ErrOrStderr()`) and allow the command to continue normally.

### Non-Functional Constraints
- **Clean Architecture**: `internal/domain` remains free of `usecase`, `adapter`, `infrastructure`, Cobra, or `net/http` imports. Base URL configuration and `/models` HTTP probing live in `internal/adapter/lmstudio` and `internal/adapter/cli` (wired in `cmd/hscli/main.go`).
- **Licensing**: All new or modified `.go` files retain `// Copyright (c) Greg PFISTER. FSL-1.1-MIT.`.

---

## 4. Edge Cases & Mitigations

| Edge Case | Mitigation |
| :--- | :--- |
| Trailing slash in `--openai-api-url` (e.g., `http://localhost:1234/v1/`) | Normalize with `strings.TrimRight(baseURL, "/")` so requests target `<baseURL>/models` and `<baseURL>/embeddings` without double slashes. |
| Empty string `--openai-api-url ""` or whitespace | Fall back to `lmstudio.DefaultBaseURL` (`http://localhost:1234/v1`). |
| LM Studio not running or port `1234` closed | `GET <openai-api-url>/models` fails fast (connection refused or 2s timeout); emit non-blocking warning/hint to `stderr` and proceed. |
| LM Studio running without `"embeddinggemma-2"` loaded | Emit non-blocking warning/hint to `stderr` naming `"embeddinggemma-2"` and the checked endpoint, then proceed. |
| Non-embedding commands (`version`, `self-update`, `--help`) | Do not invoke `CheckModelAvailability`; commands remain fast and offline-friendly. |
| Concurrent `monitor` TUI startup | Run startup check in `monitor` before `program.Run()` alongside `runStartupChecks`, keeping `stderr` warnings clean without corrupting TUI output. |

---

## 5. Implemented Changes (`hs-coach-cli`)

- **Worktree**: `/Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/.worktrees/lmstudio-model-check`
- **Branch / Commit**: `feature/lmstudio-model-check` (`ec7957b4b2ca487eb35e1ca367e708941fd8adf9`, merge-base `1e8f49169b278d2cca3245af32149a06c5d7b88d`)

### Step 1: LM Studio Adapter (`internal/adapter/lmstudio/`)
- [`internal/adapter/lmstudio/client.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/adapter/lmstudio/client.go):
  - Updated `DefaultModel` to `"embeddinggemma-2"`.
  - Added `sync.RWMutex`, `normalizeBaseURL`, `SetBaseURL(baseURL string)`, and `BaseURL() string`.
  - Added `CheckModelAvailability(ctx context.Context) error` bounded by `2 * time.Second`, calling `GET <baseURL>/models`, validating HTTP `200 OK`, decoding `{"data": [{"id": "..."}]}`, and checking for `c.model`.
- [`internal/adapter/lmstudio/client_test.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/adapter/lmstudio/client_test.go):
  - Added unit tests for `DefaultModel`, `SetBaseURL` normalization/fallback, and `CheckModelAvailability` (present, missing model, non-200, malformed JSON, unreachable, 2s timeout).

### Step 2: CLI Flag, Scoped Startup Checks & Wiring (`internal/adapter/cli/`, `cmd/hscli/`)
- [`internal/adapter/cli/root.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/adapter/cli/root.go):
  - Added `EmbedClient *lmstudio.Client` to `cli.Dependencies`.
  - Added persistent `--openai-api-url` flag (default `lmstudio.DefaultBaseURL`) and `PersistentPreRun` calling `deps.EmbedClient.SetBaseURL(openAIAPIURL)`.
  - Added `runEmbeddingModelCheck(ctx context.Context, errOut io.Writer, deps Dependencies)` emitting non-blocking `stderr` warnings on error.
- [`internal/adapter/cli/monitor.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/adapter/cli/monitor.go):
  - Invoked `runEmbeddingModelCheck` at startup alongside `runStartupChecks` before `program.Run()`.
- [`internal/adapter/cli/update.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/adapter/cli/update.go):
  - Invoked `runEmbeddingModelCheck` at startup in `cardsCmd` before `deps.UpdateCardsUC.SyncWithBackfill(cmd.Context())`.
- [`cmd/hscli/main.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/cmd/hscli/main.go):
  - Wired `EmbedClient: embedClient` into `cli.Dependencies`.
- [`internal/adapter/cli/root_test.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/adapter/cli/root_test.go) *(new)*:
  - Added unit tests for `--openai-api-url` flag help/default, `PersistentPreRun` URL propagation, offline command isolation (`version`, `--help`), and `monitor` / `update cards` startup check behavior.

---

## 6. Verification & QA Review Summary

Reviewed in [review-lmstudio-model-check.md](file:///Users/gpfister/.gemini/antigravity/brain/28a635f8-6766-4e42-a1b1-02c106e1bbf6/review-lmstudio-model-check.md) with **Verdict: PASS** (zero unplanned changes, zero lint issues, Clean Architecture and FSL-1.1-MIT headers verified):

| Check | Command | Outcome |
| :--- | :--- | :--- |
| Unit Tests (Uncached, Race Detector) | `go test -count=1 -race ./...` | **PASS** — all 9 test packages passed |
| Static Analysis | `go vet ./...` | **PASS** |
| Binary Build | `make build` | **PASS** (`bin/hscli` built) |
| Linter | `make lint` (`golangci-lint run`) | **PASS** — 0 issues |

---

## 7. Acceptance Criteria

1. **AC-1 (`DefaultModel`)**: `lmstudio.DefaultModel == "embeddinggemma-2"` and `Client.Embed` sends `"model": "embeddinggemma-2"` by default.
2. **AC-2 (`--openai-api-url`)**: `hscli --help` displays `--openai-api-url` with default `"http://localhost:1234/v1"`, and custom URLs route both `/models` and `/embeddings` requests.
3. **AC-3 (`monitor` Startup Check)**: `hscli monitor` invokes `GET <openai-api-url>/models` (2s timeout) and warns non-blockingly on `stderr` if unreachable or model missing.
4. **AC-4 (`update cards` Startup Check)**: `hscli update cards` invokes `GET <openai-api-url>/models` (2s timeout) and warns non-blockingly on `stderr` if unreachable or model missing.
5. **AC-5 (Offline Commands)**: `hscli version`, `hscli self-update`, and `hscli --help` issue zero HTTP requests to `/models`.
6. **AC-6 (Tests & Build)**: `go test -count=1 -race ./...`, `go vet ./...`, `make build`, and `make lint` pass in `hs-coach-cli`.

---

## 8. Related Architecture Decision Records

- [[architecture/decisions/adr-009-lm-studio-embeddings-and-deferred-backfill|ADR-009: LM Studio 384-Dim Vector Embeddings & Deferred Backfill]]
- [[architecture/decisions/adr-012-lmstudio-openai-api-url-and-startup-check|ADR-012: LM Studio Default Model, --openai-api-url Flag & Startup Model Check]]
