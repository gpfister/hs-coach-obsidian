---
title: "Investigation: Deferred Graph Indexing (status 400) & Non-Deterministic live-<unixnano>-<seq> Game ID"
slug: investigate-graph-indexing-status-400
status: Open (Approved Assessment — Pending Remediation)
resolution: Option A approved; embedding model confirmed as text-embedding-embeddinggemma-300m
repository: hs-coach-cli
date: 2027-01-01
tags:
  - investigation
  - bugfix
  - lmstudio
  - embeddings
  - logwatcher
  - hs-coach-cli
---

# Investigation: Deferred Graph Indexing (`status 400`) & Non-Deterministic `live-<unixnano>-<seq>` Game ID

> [!NOTE]
> **Assessment Status**: **Approved — Pending Remediation**
> **Confirmed Embedding Model**: The user confirmed the embedding model will be `text-embedding-embeddinggemma-300m` (replacing the non-loading `text-embedding-embeddinggemma-2` default).
> **Recommended Remediation**: **Option A** — rebuild `bin/hscli` from `main`, configure/use `text-embedding-embeddinggemma-300m`, and surface LM Studio HTTP error bodies in `lmstudio.Client`.

---

## 1. Summary & Observed Behavior

During `hscli monitor`, completing a live match emitted:

```text
Warning: graph indexing deferred for live-1798829669833424000-1: embedding service unavailable: status 400
```

This warning surfaces two distinct issues:
1. **LM Studio `/v1/embeddings` returned HTTP 400**, causing graph/vector indexing in LadyBugDB (`BackfillUseCase.IndexSingleGame`) to be deferred.
2. **The game ID used the legacy timestamp format `live-1798829669833424000-1`** (`live-<unixnano>-<seq>`) instead of the deterministic SHA-256 format `live-<hex24>` introduced in `hs-coach-cli` PR #6 (`027b7d9` / `cc3b83d`).

---

## 2. Root Cause Analysis

### 2.1 Why `embedding service unavailable: status 400` occurs

1. **LM Studio fails to load the default model `text-embedding-embeddinggemma-2`**:
   - `hscli` defaults to `lmstudio.DefaultModel = "text-embedding-embeddinggemma-2"` in [client.go](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/adapter/lmstudio/client.go#L22-L23).
   - A direct `POST http://localhost:1234/v1/embeddings` probe with `{"model":"text-embedding-embeddinggemma-2","input":["..."]}` returns **HTTP 400** with body:
     ```json
     {"error":"Failed to load model \"text-embedding-embeddinggemma-2\". Error: Error loading model."}
     ```
   - `lms status` / `lms ls` confirms `text-embedding-embeddinggemma-2` (`271M`, `gemma-embedding2`) is **not loaded** in LM Studio (only `google/gemma-4-e2b` and `text-embedding-nomic-embed-text-v1.5` were loaded).
   - **Confirmed Target Model**: `text-embedding-embeddinggemma-300m`.
2. **Error body is discarded by `lmstudio.Client.Embed`**:
   - In [client.go](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/adapter/lmstudio/client.go#L134-L136), non-200 responses immediately return `fmt.Errorf("%w: status %d", domain.ErrEmbeddingUnavailable, resp.StatusCode)` without reading `resp.Body`, hiding LM Studio's actual error message.
3. **Startup check (`CheckModelAvailability`) only checks `/v1/models`**:
   - In [client.go](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/adapter/lmstudio/client.go#L166-L202), `CheckModelAvailability` queries `GET /v1/models`. LM Studio's `/v1/models` returns all downloaded models on disk (including `text-embedding-embeddinggemma-2`), even when the model is not loaded and fails to load on inference.
4. **Dimension mismatch with the alternative loaded model**:
   - `text-embedding-nomic-embed-text-v1.5` is loaded and returns HTTP 200 on `/v1/embeddings`, but produces **768-dimensional** vectors, whereas `domain.EmbeddingDimensions` is hardcoded to `384` in [game.go](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/domain/game.go#L30-L31), [client.go](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/adapter/lmstudio/client.go#L152), and [repository.go](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/adapter/storage/ladybug/repository.go#L87-L108).

### 2.2 Why the game ID is still `live-1798829669833424000-1`

- Deterministic IDs (`"live-" + hex.EncodeToString(sum[:12])`) were implemented in [parser.go](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/adapter/logwatcher/parser.go#L66-L71) in commit `027b7d9` (merged via PR #6 `cc3b83d` at `2027-01-01 16:42:57 +0100`).
- However, the built binary at [hscli](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/bin/hscli) was built at `Jan 1 16:41` from commit `afcce95` (PR #5) and has **not been rebuilt** since PR #6 (`cc3b83d`) and PR #7 (`5609948`) were merged.
- `./bin/hscli version` reports `hscli version afcce95`, and `strings` confirms it still contains the old `live-%d-%d` format string. The timestamp `1798829669` (`2027-01-01 18:54:29 UTC`) matches running that stale `bin/hscli` binary.

---

## 3. Evaluated Solutions & Decision

### Option A (Recommended / Approved): Rebuild `bin/hscli` + Surface LM Studio Error Bodies & Use `text-embedding-embeddinggemma-300m`
1. **Operational / Immediate**:
   - Rebuild and sign `bin/hscli` from `main` (`make all` in `hs-coach-cli/`) so deterministic `live-<sha256>` game IDs and TOML config support are active.
   - Use/load `text-embedding-embeddinggemma-300m` in LM Studio (and update default/configured embedding model accordingly).
2. **Code Improvements (`hs-coach-cli`)**:
   - Update `lmstudio.Client.Embed` (and `CheckModelAvailability`) in [client.go](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/adapter/lmstudio/client.go#L134-L136) to read a bounded snippet of `resp.Body` (e.g., up to 512 bytes, parsing OpenAI `{"error": {"message": ...}}` or `{"error": "..."}`) and include it in the returned error (e.g., `embedding service unavailable: status 400: Failed to load model ...`).
   - Optionally enhance `CheckModelAvailability` (or `hscli monitor` startup) to probe `/v1/embeddings` with a lightweight test string or clearly warn when a model is listed in `/v1/models` but fails to load.
- **Pros**: Eliminates silent 400 diagnosis blind spots, preserves 384-dim LadyBugDB vector schema compatibility, and immediately resolves the stale binary issue.
- **Cons**: Requires `text-embedding-embeddinggemma-300m` (or another 384-dim model) to load cleanly in LM Studio.

### Option B: Support Configurable Embedding Dimensions (e.g., 768 for `nomic-embed-text-v1.5`)
- Make `EmbeddingDimensions` configurable (or dynamically derived / 768) in `domain`, `lmstudio.Client`, and LadyBugDB schema (`FLOAT[N]`), allowing `text-embedding-nomic-embed-text-v1.5` to work out of the box.
- **Pros**: Works immediately with `text-embedding-nomic-embed-text-v1.5`.
- **Cons**: Requires LadyBugDB schema migration if `graph.db` already has `FLOAT[384]` columns, and adds schema/model coupling complexity.

---

## 4. Verification & Validation Plan

1. **Rebuild & Version Check**:
   - Run `make all` in `hs-coach-cli/` and verify `./bin/hscli version` reports the latest `main` commit (`5609948` or newer) and `strings ./bin/hscli` no longer contains `live-%d-%d`.
2. **Unit Tests**:
   - Run `go test -v -race ./...` in `hs-coach-cli/`, including new unit tests in `internal/adapter/lmstudio/client_test.go` verifying HTTP 400 error body extraction.
3. **Live LM Studio Probe**:
   - Verify `curl -s http://localhost:1234/v1/embeddings` returns HTTP 200 for `text-embedding-embeddinggemma-300m`, and run `hscli monitor` against a test/live `Power.log` to confirm deterministic `live-<hex24>` IDs and successful LadyBugDB graph indexing without `status 400` warnings.

---

## 5. Cross-References
- **Approved Assessment Source**: [issue-assessment.md](file:///Users/gpfister/.gemini/antigravity/brain/d3eda769-c369-40d9-b36a-f429628b05f3/issue-assessment.md)
- **Related Features**:
  - [[features/lmstudio-model-check|LM Studio Model Check]]
  - [[features/embedding-model-option|Embedding Model Option]]
  - [[features/toml-config|TOML Configuration]]
  - [[features/hscli-reliability-signing|hscli Reliability & Signing]]
