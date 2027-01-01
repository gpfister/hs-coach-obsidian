---
title: "ADR-013: Configurable Embedding Model & text-embedding-embeddinggemma-2 Default"
status: Accepted
date: 2027-01-01
tags:
  - adr
  - embeddings
  - lmstudio
  - cli
  - hs-coach-cli
---

# ADR-013: Configurable Embedding Model & `text-embedding-embeddinggemma-2` Default

## Status
**Accepted** *(amends the default model identifier and runtime configuration in [[architecture/decisions/adr-012-lmstudio-openai-api-url-and-startup-check|ADR-012]])*

## Context
In [[architecture/decisions/adr-012-lmstudio-openai-api-url-and-startup-check|ADR-012]], `lmstudio.DefaultModel` was set to `"embeddinggemma-2"` and `--openai-api-url` was exposed as a persistent CLI flag, while the embedding model name itself remained hardcoded at runtime. In practice:
1. LM Studio exposes the embedding model under the identifier `"text-embedding-embeddinggemma-2"`.
2. Users running alternative embedding models in LM Studio or OpenAI-compatible proxies needed a runtime CLI flag to override the model name without recompiling `hscli`.
3. `lmstudio.Client.model` needed thread-safe runtime mutation (`SetModel` / `Model`) and synchronized reads in `Embed` and `CheckModelAvailability`, mirroring `SetBaseURL` / `BaseURL`.

## Decision
1. **Default Model Identifier**: Update `lmstudio.DefaultModel` in [`internal/adapter/lmstudio/client.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/adapter/lmstudio/client.go) to `"text-embedding-embeddinggemma-2"`.
2. **Thread-Safe Runtime Model Configuration**: Add `normalizeModel(model string) string`, `SetModel(model string)`, and `Model() string` on `*lmstudio.Client` guarded by `c.mu` (`sync.RWMutex`), and read the active model via `c.Model()` in both `Embed` and `CheckModelAvailability`. Empty or whitespace-only inputs fall back to `DefaultModel`.
3. **Global `--embedding-model` Persistent Flag**: Register `--embedding-model` on `rootCmd` in [`internal/adapter/cli/root.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/adapter/cli/root.go) (defaulting to `lmstudio.DefaultModel`), apply it in `PersistentPreRun` via `deps.EmbedClient.SetModel(embeddingModel)`, and format `runEmbeddingModelCheck` stderr warnings using `deps.EmbedClient.Model()` with hints referencing both `--embedding-model` and `--openai-api-url`.
4. **Domain Boundary Preservation**: Keep `internal/domain/ports.go` (`EmbeddingClient`) unchanged, confining model configuration to the `lmstudio` and `cli` adapters.

## Consequences
- **Positive**: Aligns `hscli` out-of-the-box with LM Studio's `"text-embedding-embeddinggemma-2"` model ID, enables runtime model switching via `--embedding-model`, ensures race-free model updates under `go test -race ./...`, and preserves offline-friendly behavior for `version` and `--help`.
- **Negative**: Users who previously relied on the `"embeddinggemma-2"` default must either load `"text-embedding-embeddinggemma-2"` in LM Studio or pass `--embedding-model embeddinggemma-2`.
