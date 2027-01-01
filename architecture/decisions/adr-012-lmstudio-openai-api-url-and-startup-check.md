---
title: "ADR-012: LM Studio Default Model, --openai-api-url Flag & Startup Model Check"
status: Accepted
date: 2027-01-01
tags:
  - adr
  - embeddings
  - lmstudio
  - cli
  - hs-coach-cli
---

# ADR-012: LM Studio Default Model, `--openai-api-url` Flag & Startup Model Check

## Status
**Accepted** *(amends the default model identifier in [[architecture/decisions/adr-009-lm-studio-embeddings-and-deferred-backfill|ADR-009]])*

## Context
In [[architecture/decisions/adr-009-lm-studio-embeddings-and-deferred-backfill|ADR-009]], `internal/adapter/lmstudio` targeted `http://localhost:1234/v1` with `DefaultModel` set to `"mlx-community/embeddinggemma-2-bf16"`. In practice:
1. Local LM Studio setups expose the embedding model under `"embeddinggemma-2"`.
2. Hardcoding `http://localhost:1234/v1` in `cmd/hscli/main.go` prevented users from pointing `hscli` at a custom port, host, or OpenAI-compatible proxy at runtime.
3. `hscli monitor` and `hscli update cards` did not probe model availability at startup, delaying feedback until background backfill ran—while offline commands (`version`, `self-update`, `help`) must remain network-free.

## Decision
1. **Default Model Identifier**: Set `lmstudio.DefaultModel` in `internal/adapter/lmstudio/client.go` to `"embeddinggemma-2"`.
2. **Global `--openai-api-url` Flag**: Add a persistent `--openai-api-url` string flag on `rootCmd` (defaulting to `lmstudio.DefaultBaseURL`, `"http://localhost:1234/v1"`), applied in `PersistentPreRun` via thread-safe `lmstudio.Client.SetBaseURL` (normalizing trailing slashes and falling back to `DefaultBaseURL` on empty input).
3. **Scoped, Non-Blocking Startup Check**: Implement `lmstudio.Client.CheckModelAvailability(ctx)` bounded by a strict `2 * time.Second` timeout that queries `GET <baseURL>/models` and verifies `"embeddinggemma-2"` is present in `data[].id`. Invoke this check at startup **only** in `hscli monitor` (prior to `program.Run()`) and `hscli update cards`, emitting a non-blocking warning/hint to `stderr` on failure so SQLite telemetry and card sync continue uninterrupted.

## Consequences
- **Positive**: Matches actual local LM Studio model naming (`"embeddinggemma-2"`), supports custom OpenAI-compatible endpoints via `--openai-api-url`, surfaces misconfigurations immediately at startup without stalling CLI execution (`<= 2s`), and keeps `version`, `self-update`, and `help` completely offline.
- **Negative**: Adds a `<= 2s` startup probe when LM Studio is unreachable during `hscli monitor` or `hscli update cards`, and relies on the `/v1/models` endpoint returning standard OpenAI `{"data": [{"id": "..."}]}` JSON.
