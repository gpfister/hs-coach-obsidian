---
title: "Feature: Configurable Embedding Model (text-embedding-embeddinggemma-2 & --embedding-model)"
slug: embedding-model-option
status: planned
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

# Feature: Configurable Embedding Model (`embedding-model-option`)

- **Status**: **Planned** (Specification & Plan Approved; pending implementation in `hs-coach-cli` `feature/embedding-model-option`)
- **Target Repository**: `hs-coach-cli` (worktree `.worktrees/embedding-model-option`, branch `feature/embedding-model-option`, base `main`)
- **Approved Specification**: [specification.md](file:///Users/gpfister/.gemini/antigravity/brain/9e4b1806-02af-4010-b4ad-992a20b7a202/specification.md)
- **Approved Plan**: [plan.md](file:///Users/gpfister/.gemini/antigravity/brain/9e4b1806-02af-4010-b4ad-992a20b7a202/plan.md)
- **Related ADR**: [[architecture/decisions/adr-013-configurable-embedding-model-option|ADR-013: Configurable Embedding Model & text-embedding-embeddinggemma-2 Default]]
- **Design Resources**: `N/A — Non-UI task`
- **Local Deployment**: Not Required (pure Go CLI binary built via `make build`)

---

## 1. Summary & Motivation

Update the default LM Studio text embedding model in `hs-coach-cli` from `"embeddinggemma-2"` to `"text-embedding-embeddinggemma-2"` and expose a new optional persistent CLI flag `--embedding-model <model>` (defaulting to `"text-embedding-embeddinggemma-2"`).

Previously (following [[features/lmstudio-model-check|lmstudio-model-check]]), `lmstudio.DefaultModel` was hardcoded to `"embeddinggemma-2"` in [`internal/adapter/lmstudio/client.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/adapter/lmstudio/client.go), and `hscli` only allowed overriding the LM Studio base URL (`--openai-api-url`), not the embedding model name. Supporting `--embedding-model` aligns `hscli` with LM Studio's `text-embedding-embeddinggemma-2` model identifier and allows users to select an alternative embedding model at runtime without recompiling.

---

## 2. Architecture & Runtime Flow

```mermaid
sequenceDiagram
    participant User as User / CLI
    participant Root as rootCmd (PersistentPreRun)
    participant LMS as lmstudio.Client
    participant Cmd as monitor / update cards

    User->>Root: hscli [--embedding-model MODEL] [--openai-api-url URL] <command>
    Root->>LMS: SetBaseURL(openAIAPIURL)
    Root->>LMS: SetModel(embeddingModel)
    Note over LMS: normalizeModel trims whitespace;<br/>falls back to DefaultModel ("text-embedding-embeddinggemma-2") if empty

    alt Command is monitor or update cards
        Cmd->>LMS: CheckModelAvailability(ctx) [2s timeout]
        LMS->>LMS: Read active model via c.Model() (RLock)
        LMS->>LMS: GET <baseURL>/models
        alt 200 OK & active model in data[].id
            LMS-->>Cmd: nil (ready)
        else Unreachable / Timeout / Non-200 / Missing Model
            LMS-->>Cmd: domain.ErrEmbeddingUnavailable
            Cmd-->>User: Non-blocking warning to stderr naming deps.EmbedClient.Model()<br/>with --embedding-model / --openai-api-url hint
        end
        Cmd->>Cmd: Continue normal execution
    else Command is version or --help
        Note over Cmd: Offline-friendly: SetModel still applied,<br/>0 /models HTTP requests
    end
```

---

## 3. Functional & Non-Functional Requirements

### FR-1: Update Default Embedding Model Constant
- In [`internal/adapter/lmstudio/client.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/adapter/lmstudio/client.go), update `DefaultModel` from `"embeddinggemma-2"` to `"text-embedding-embeddinggemma-2"`.
- `NewClient(baseURL, model string, httpClient *http.Client)` continues to fall back to `DefaultModel` when `strings.TrimSpace(model) == ""`, and trims surrounding whitespace on non-empty model values.

### FR-2: Runtime Model Configuration on `lmstudio.Client`
- Add thread-safe `SetModel(model string)` and `Model() string` methods on `*lmstudio.Client` (mirroring `SetBaseURL` and `BaseURL` guarded by `c.mu`).
- `SetModel` normalizes input via `normalizeModel`:
  - If `strings.TrimSpace(model) == ""`, fall back to `DefaultModel` (`"text-embedding-embeddinggemma-2"`).
  - Otherwise, store `strings.TrimSpace(model)`.
- `Embed` and `CheckModelAvailability` read the model name via `c.Model()` so all model reads are race-free.

### FR-3: Persistent CLI Flag `--embedding-model`
- In [`internal/adapter/cli/root.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/adapter/cli/root.go) (`NewRootCmd`), register an optional persistent string flag on `rootCmd`:
  - Flag name: `--embedding-model`
  - Default value: `lmstudio.DefaultModel` (`"text-embedding-embeddinggemma-2"`)
  - Description: `"Embedding model name for LM Studio embeddings"`
- In `rootCmd.PersistentPreRun`, when `deps.EmbedClient != nil`, invoke `deps.EmbedClient.SetModel(embeddingModel)` alongside `deps.EmbedClient.SetBaseURL(openAIAPIURL)`.

### FR-4: Startup Model Availability Check & Warning Accuracy
- In [`internal/adapter/cli/root.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/adapter/cli/root.go) (`runEmbeddingModelCheck`), format the non-blocking stderr warning using `deps.EmbedClient.Model()` instead of `lmstudio.DefaultModel`.
- Update the warning hint text to reference both `--embedding-model` and `--openai-api-url`:
  `"Warning: LM Studio embedding model %q is unavailable at %s (%v). Vector embedding backfill may be skipped; load the model or pass --embedding-model / --openai-api-url to override.\n"`
- Offline commands (`version`, `--help`) continue to skip `runEmbeddingModelCheck` (zero `/models` HTTP requests) while still applying `SetModel(embeddingModel)` in `PersistentPreRun`.

### FR-5: Domain Boundary Preservation
- [`internal/domain/ports.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/domain/ports.go) (`EmbeddingClient` interface) remains unchanged (`Embed(ctx context.Context, texts []string) ([][]float32, error)`), preserving Clean Architecture inward-only dependencies.

### Non-Functional Requirements
- **Concurrency & Thread Safety**: All reads and writes to `Client.model` synchronized via `Client.mu` (`sync.RWMutex`), passing `go test -race ./...`.
- **Backward Compatibility**: `lmstudio.NewClient(baseURL, model, httpClient)` signature and behavior remain backward-compatible; omitting `--embedding-model` uses `"text-embedding-embeddinggemma-2"`.
- **Latency & Non-Blocking Startup**: Startup model availability check retains its `2 * time.Second` timeout (`modelCheckTimeout`) and remains non-blocking on failure.
- **Licensing**: All modified Go files preserve the `// Copyright (c) Greg PFISTER. FSL-1.1-MIT.` header.

---

## 4. Edge Cases & Mitigations

| Edge Case | Expected Behavior / Mitigation |
| :--- | :--- |
| `--embedding-model ""` or `--embedding-model "   "` | `normalizeModel` trims whitespace and falls back to `DefaultModel` (`"text-embedding-embeddinggemma-2"`), matching `--openai-api-url` fallback semantics. |
| `--embedding-model "  custom-model  "` | `normalizeModel` trims leading/trailing whitespace and sets `c.model` to `"custom-model"`. |
| Custom `--embedding-model` not loaded in LM Studio | `CheckModelAvailability` queries `GET <baseURL>/models`, returns `domain.ErrEmbeddingUnavailable` mentioning the custom model, and `runEmbeddingModelCheck` logs a non-blocking warning with that custom model name. |
| `deps.EmbedClient == nil` in tests or commands | `PersistentPreRun` and `runEmbeddingModelCheck` guard against `nil` `deps.EmbedClient` without panicking. |
| Offline subcommands (`hscli version`, `hscli --help`) | `PersistentPreRun` updates `EmbedClient.SetModel` if `EmbedClient != nil`, and 0 `/models` HTTP requests are made. |

---

## 5. Implementation Plan (`hs-coach-cli`)

- **Worktree**: `/Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/.worktrees/embedding-model-option` (`feature/embedding-model-option`)
- **Step 1 (`FR-1`, `FR-2`)**: Update `DefaultModel`, add `normalizeModel`, update `NewClient`, add thread-safe `SetModel`/`Model`, and use `c.Model()` in `Embed` and `CheckModelAvailability` in [`internal/adapter/lmstudio/client.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/adapter/lmstudio/client.go).
- **Step 2 (`FR-3`, `FR-4`)**: Register persistent `--embedding-model` flag, call `deps.EmbedClient.SetModel(embeddingModel)` in `PersistentPreRun`, and update `runEmbeddingModelCheck` warning message in [`internal/adapter/cli/root.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/adapter/cli/root.go).
- **Step 3 (`FR-5`)**: Verify [`internal/domain/ports.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/domain/ports.go) remains unchanged.
- **Step 4 (Tests)**: Update and expand [`internal/adapter/lmstudio/client_test.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/adapter/lmstudio/client_test.go) and [`internal/adapter/cli/root_test.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/adapter/cli/root_test.go), then verify with `go test -race ./...`, `golangci-lint run`, and `make build`.

---

## 6. Verifiable Acceptance Criteria

1. `lmstudio.DefaultModel` equals `"text-embedding-embeddinggemma-2"`.
2. `lmstudio.NewClient("", "", nil).Model()` returns `"text-embedding-embeddinggemma-2"`.
3. `Client.SetModel("  custom-embed  ")` updates `Client.Model()` to `"custom-embed"`, and `Client.SetModel("   ")` resets `Client.Model()` to `"text-embedding-embeddinggemma-2"`.
4. `Client.Embed` sends `"model": "<configured-model>"` in `POST /embeddings`, and `Client.CheckModelAvailability` checks for `<configured-model>` in `GET /models` `data[].id`.
5. `hscli --help` displays `--embedding-model` with default `"text-embedding-embeddinggemma-2"`.
6. Running `hscli --embedding-model custom-model --openai-api-url <url> update cards` (or `monitor`) checks `/models` for `"custom-model"` and, if missing, emits a non-blocking warning on stderr naming `"custom-model"`.
7. Running `hscli --embedding-model custom-model version` updates `EmbedClient.Model()` to `"custom-model"` and performs 0 `/models` HTTP requests.
8. All unit tests in `internal/adapter/lmstudio/client_test.go` and `internal/adapter/cli/root_test.go` pass under `go test -race ./...`.
