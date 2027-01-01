---
title: "ADR-018: 768-Dimensional Vector Embeddings Without Auto-Migration & hscli purge-data"
status: Accepted
date: 2027-01-01
tags:
  - adr
  - embeddings
  - ladybugdb
  - cli
  - hs-coach-cli
---

# ADR-018: 768-Dimensional Vector Embeddings Without Auto-Migration & `hscli purge-data`

## Status
**Accepted** *(amends the 384-dimensional vector size in [[architecture/decisions/adr-009-lm-studio-embeddings-and-deferred-backfill|ADR-009]] and complements [[architecture/decisions/adr-017-lmstudio-default-model-300m-and-error-surfacing|ADR-017]])*

## Context
Following [[architecture/decisions/adr-017-lmstudio-default-model-300m-and-error-surfacing|ADR-017]], `hs-coach-cli` (`hscli`) defaults to `text-embedding-embeddinggemma-300m` in LM Studio, which outputs **768-dimensional** embedding vectors. However, `domain.EmbeddingDimensions`, `domain.ErrInvalidEmbeddingDimension`, and the LadyBugDB (`graph.db`) schema (`Card.card_embedding` and `State.state_embedding` in `FLOAT[384]`) still enforce **384** dimensions, causing embedding validation and graph insertion to fail.

Additionally, existing local `graph.db` instances created with `FLOAT[384]` cannot be altered in-place without recreating the schema and re-indexing data. Implementing an automatic `384 -> 768` migration adds complexity for minimal benefit in a local-first MVP database, so users need a safe, offline-capable command to clear local data cleanly.

## Decision
1. **Adopt Fixed 768-Dimensional Vectors**:
   - Update `domain.EmbeddingDimensions` in [`internal/domain/game.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/domain/game.go) from `384` to `768`.
   - Update `domain.ErrInvalidEmbeddingDimension` in [`internal/domain/errors.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/domain/errors.go) to `"invalid embedding dimension: expected 768"`.
   - Update LadyBugDB DDL in [`internal/adapter/storage/ladybug/driver_cgo.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/adapter/storage/ladybug/driver_cgo.go) to `FLOAT[768]` for `Card.card_embedding` and `State.state_embedding`.
2. **No Automatic `384 -> 768` Migration**:
   - Do not implement automatic schema or vector migration logic for existing `graph.db` files.
3. **Add Offline `hscli purge-data` Command**:
   - Implement `PurgeDataUseCase` in `internal/usecase/purge_data.go` (Go stdlib only, adhering to [[architecture/decisions/adr-001-clean-architecture|ADR-001]]) to idempotently remove `games.db`, `games.db-wal`, `games.db-shm`, and `graph.db/`.
   - Expose `hscli purge-data` in `internal/adapter/cli/purge_data.go` with interactive `y/N` confirmation (defaulting to abort on empty, non-`y`/`yes`, or EOF) and `--yes` / `-y` / `--force` flags.
   - Skip startup card/update checks, LM Studio model checks, and opening SQLite/LadyBugDB handles in [`cmd/hscli/main.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/cmd/hscli/main.go) when `purge-data` is invoked so deletion succeeds offline and without OS file locks on macOS and Windows.

## Consequences
- **Positive**: `hscli` aligns end-to-end with `text-embedding-embeddinggemma-300m`'s 768-dimensional output; users have a safe, idempotent, cross-platform command to reset local databases before re-indexing; no fragile in-place DDL migration code is needed.
- **Negative**: Existing users with 384-dim `graph.db` databases must run `hscli purge-data` and re-index cards/games after upgrading.
