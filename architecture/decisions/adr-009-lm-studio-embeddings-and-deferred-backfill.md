---
title: "ADR-009: LM Studio 384-Dim Vector Embeddings & Deferred Backfill"
status: Accepted
date: 2027-01-01
tags:
  - adr
  - embeddings
  - lmstudio
  - vector-search
  - hs-coach-cli
---

# ADR-009: LM Studio 384-Dim Vector Embeddings & Deferred Backfill

## Status
**Accepted**

## Context
`graph.db` indexes `State.state_embedding` and `Card.card_embedding` using 384-dimensional cosine similarity vectors (`idx_state_embedding`, `idx_card_embedding`). Embedding generation relies on a local inference server, which may be offline or paused while a user is actively playing Hearthstone or updating card metadata.

## Decision
1. Implement `domain.EmbeddingClient` in `internal/adapter/lmstudio` targeting the local LM Studio OpenAI-compatible HTTP API at `http://localhost:1234/v1` with model `mlx-community/embeddinggemma-2-bf16`, enforcing `384`-dimensional `[]float32` output validation.
2. Treat LM Studio unavailability or embedding dimension errors as **non-fatal** during `hscli monitor` and `hscli update cards`: commit records durably to `games.db` with `graph_indexed_at = NULL` (or unindexed card status) and emit a warning.
3. Implement automatic **deferred backfill** (`internal/usecase/backfill.go`) that queries unindexed games (`graph_indexed_at IS NULL`) and unindexed cards from `games.db`, generates embeddings once LM Studio is reachable, indexes them into `graph.db`, and updates `graph_indexed_at` in `games.db`.

## Consequences
- **Positive**: Local-first privacy with zero cloud API keys; live match monitoring never blocks or drops games when LM Studio is stopped; eventual consistency into `graph.db`.
- **Negative**: Semantic similarity queries in `graph.db` exclude unindexed games/cards until LM Studio is started and deferred backfill completes.
