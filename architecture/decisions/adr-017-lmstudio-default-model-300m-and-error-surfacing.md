---
title: "ADR-017: LM Studio text-embedding-embeddinggemma-300m Default & Bounded HTTP Error-Body Surfacing"
status: Accepted
date: 2027-01-01
tags:
  - adr
  - embeddings
  - lmstudio
  - error-handling
  - hs-coach-cli
---

# ADR-017: LM Studio `text-embedding-embeddinggemma-300m` Default & Bounded HTTP Error-Body Surfacing

## Status
**Accepted** *(amends the default model identifier in [[architecture/decisions/adr-013-configurable-embedding-model-option|ADR-013]] and extends error diagnostics in `lmstudio.Client`)*

## Context
Following [[investigations/graph-indexing-status-400-and-stale-game-id|Investigation: Deferred Graph Indexing (status 400) & Stale Game ID]]:
1. `lmstudio.DefaultModel` was set to `"text-embedding-embeddinggemma-2"` in [[architecture/decisions/adr-013-configurable-embedding-model-option|ADR-013]], which fails to load in LM Studio (`HTTP 400`: `Failed to load model "text-embedding-embeddinggemma-2". Error: Error loading model.`).
2. `lmstudio.Client.Embed` and `lmstudio.Client.CheckModelAvailability` discarded `resp.Body` on non-200 HTTP responses, emitting only `embedding service unavailable: status 400` and obscuring actionable LM Studio diagnostics.
3. The local [`bin/hscli`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/bin/hscli) artifact was stale (built from `afcce95`, prior to deterministic `live-<hex24>` IDs merged in PR #6).

## Decision
1. **Update Default Model to `text-embedding-embeddinggemma-300m`**:
   - Change `lmstudio.DefaultModel` in [`internal/adapter/lmstudio/client.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/adapter/lmstudio/client.go) from `"text-embedding-embeddinggemma-2"` to `"text-embedding-embeddinggemma-300m"` and update any stale references across `hs-coach-cli`.
   - Preserve runtime overrides via `--embedding-model`, `config.toml`, and `SetModel`.
2. **Bounded HTTP Error-Body Extraction (`extractErrorDetail`)**:
   - Add `maxErrorBodyBytes = 512` and a shared helper `extractErrorDetail(r io.Reader) string` using `io.LimitReader(r, maxErrorBodyBytes)` to prevent unbounded memory allocation on malformed or large error responses.
   - Parse both LM Studio string errors (`{"error": "..."}`) and OpenAI object errors (`{"error": {"message": "..."}}`), falling back to trimmed raw text for non-JSON responses.
   - Surface the extracted detail in both `Client.Embed` and `Client.CheckModelAvailability` while continuing to wrap `domain.ErrEmbeddingUnavailable`.
3. **Clean Architecture & Binary Rebuild**:
   - Confine all changes to `internal/adapter/lmstudio` (and configuration defaults if any), keeping `internal/domain` and `internal/usecase` untouched.
   - Rebuild and sign `bin/hscli` via `make all` so the binary includes both the embedding fix and deterministic `live-<hex24>` game IDs.

## Consequences
- **Positive**: `hscli` defaults to a working LM Studio embedding model (`text-embedding-embeddinggemma-300m`), deferred-indexing warnings surface actionable LM Studio error messages instead of opaque status codes, `errors.Is(err, domain.ErrEmbeddingUnavailable)` fallback behavior is preserved, and `bin/hscli` is synchronized with `main`.
- **Negative**: Users who explicitly cached or depended on `"text-embedding-embeddinggemma-2"` as the implicit default must either pull `"text-embedding-embeddinggemma-300m"` or override via `--embedding-model` / `config.toml`.
