---
title: "Feature: Local Dual-Engine Game Storage"
slug: local-dual-engine-game-storage
status: merged
date: 2027-01-01
tags:
  - feature
  - specification
  - plan
  - hs-coach-cli
  - sqlite
  - ladybugdb
  - embeddings
---

# Feature: Local Dual-Engine Game Storage (`local-dual-engine-game-storage`)

- **Status**: **Merged** (`hs-coach-cli` PR #3: `https://github.com/gpfister/hs-coach-cli/pull/3`, commit `1e8f491`)
- **Target Repository**: `hs-coach-cli` (`feature/local-dual-engine-game-storage` → `main`, feature commit `afd9b4a`, merged at `1e8f491`)
- **Approved Specification**: [specification.md](file:///Users/gpfister/.gemini/antigravity/brain/0a3521bc-0442-4d3a-9e24-a96ccf65b999/specification.md)
- **Approved Plan**: [plan.md](file:///Users/gpfister/.gemini/antigravity/brain/0a3521bc-0442-4d3a-9e24-a96ccf65b999/plan.md)
- **QA Review Report**: [review-local-dual-engine-game-storage.md](file:///Users/gpfister/.gemini/antigravity/brain/0a3521bc-0442-4d3a-9e24-a96ccf65b999/review-local-dual-engine-game-storage.md)
- **Design Resources**: `N/A — Non-UI task (CLI + non-fullscreen Bubble Tea terminal output only)`
- **Local Deployment**: Not Required (standalone local CLI binary)

---

## 1. Problem Motivation

Previously, `hs-coach-cli` persisted replays and card metadata solely into an embedded LadyBugDB instance and restricted `hscli monitor` recording to Standard format games. To support rich relational querying, canonical deck deduplication, turn-by-turn telemetry, full card catalog storage, and semantic similarity search over game states and cards—without risking data loss when local embedding inference is offline—`hs-coach-cli` introduces a **dual-engine local storage architecture**:

1. **SQLite (`games.db`)**: Durable, transactional system of record for canonicalized decks, matches, compressed raw replays, turn-by-turn telemetry, OTK classifications, and the full Hearthstone card catalog.
2. **LadyBugDB (`graph.db`)**: Analytical graph and vector similarity engine (`State` and `Card` 384-dimensional cosine embeddings via local LM Studio).

In addition, `hscli monitor --local-db` is expanded to record **all Hearthstone formats**, automatically backfills unindexed games/cards into `graph.db` when LM Studio becomes reachable, and emits a non-fatal compatibility warning when Hearthstone updates beyond `CompatibleHearthstonePatch` (`"31.4"`).

---

## 2. Architecture & Data Flows

### Clean Architecture Layering

```mermaid
flowchart LR
    CMD["cmd/hscli/main.go (Composition Root)"]
    INFRA["internal/infrastructure/config (Paths & Compatible Patch)"]
    ADAPTER_SQL["internal/adapter/storage/sqlite (games.db)"]
    ADAPTER_LBG["internal/adapter/storage/ladybug (graph.db)"]
    ADAPTER_LMS["internal/adapter/lmstudio (384-dim Embeddings)"]
    ADAPTER_OTHER["internal/adapter/cli, logwatcher, hearthstonejson"]
    USECASE["internal/usecase (Monitor, UpdateCards, ClassifyOTK, Backfill)"]
    DOMAIN["internal/domain (Entities, Errors, Replay/Card/GraphStore/EmbeddingClient Ports)"]

    CMD --> INFRA
    CMD --> ADAPTER_SQL
    CMD --> ADAPTER_LBG
    CMD --> ADAPTER_LMS
    CMD --> ADAPTER_OTHER
    CMD --> USECASE
    INFRA --> DOMAIN
    ADAPTER_SQL --> DOMAIN
    ADAPTER_LBG --> DOMAIN
    ADAPTER_LMS --> DOMAIN
    ADAPTER_OTHER --> USECASE
    ADAPTER_OTHER --> DOMAIN
    USECASE --> DOMAIN
```

### Strict Write Ordering & Deferred Backfill Sequence

```mermaid
sequenceDiagram
    participant UC as MonitorUseCase / UpdateCardsUseCase
    participant SQL as SQLite (games.db)
    participant LMS as LM Studio (localhost:1234/v1)
    participant LBG as LadyBugDB (graph.db)

    UC->>SQL: Begin sql.Tx
    UC->>SQL: Upsert decks, deck_aliases, games, raw_replays, game_turns / cards
    SQL-->>UC: Commit durable (graph_indexed_at = NULL)

    UC->>LMS: POST /v1/embeddings (mlx-community/embeddinggemma-2-bf16)
    alt LM Studio Reachable (384-dim float32)
        LMS-->>UC: 384-dim embeddings
        UC->>LBG: IndexGame / IndexCards (Nodes, Edges, Vector Indexes)
        LBG-->>UC: Success
        UC->>SQL: Update graph_indexed_at = NOW()
    else LM Studio Offline / Error
        LMS-->>UC: ErrEmbeddingUnavailable (non-fatal)
        UC-->>UC: Emit warning; leave graph_indexed_at = NULL
        Note over UC,SQL: Deferred Backfill retries automatically when LM Studio is reachable
    end
```

---

## 3. Functional Requirements Summary

### FR-1: Data Directory & Dual-Engine Lifecycle
- **Data Directory**: `~/.hscli` on macOS/Unix (`darwin`) and `%USERPROFILE%\.hscli` on Windows (`windows`), resolved via `internal/infrastructure/config/paths.go` (`DataDirForOS`, `DefaultGamesDBPath()`, `DefaultGraphDBPath()`).
- **SQLite (`<data_dir>/games.db`)**: Pure-Go `modernc.org/sqlite` (no CGO required), initialized with `PRAGMA journal_mode = WAL;` and `PRAGMA foreign_keys = ON;`.
- **LadyBugDB (`<data_dir>/graph.db`)**: Preserves build-tag isolation (`cgo && ladybug_native` using `github.com/LadybugDB/go-ladybug`, and `!ladybug_native` pure-Go fallback for cross-platform CI/tests).
- **Primary Key (`game_id`)**: UUIDv4 or deterministic SHA-256 hex digest of `(start_ts, friendly_account_hi_lo, opponent_battletag, first_turn_seed)`.
- **Strict Write Ordering**: Commit to `games.db` inside a single `sql.Tx` first -> execute graph ETL + vector indexing into `graph.db` -> update `games.graph_indexed_at` in `games.db`.

### FR-2: SQLite Relational Schema (`games.db`)
- **Tables**: `decks` (canonical SHA-256 of sorted card list/deckstring), `deck_aliases`, `games`, `raw_replays` (`zstd`, `gzip`, or `none` compression), `game_turns` (including generated `mana_wasted`), `cards` (with unindexed/sync tracking for deferred `graph.db` vector indexing), and `meta`.
- **Indexes**: `idx_games_player_deck`, `idx_games_matchup`, `idx_games_otk`.
- **Natural Opponent Deck Filtering**: Include only cards where `CREATOR` / `CREATOR_DBID` is unset or `0` and `ZONE=DECK`.
- **OTK Classification (`ClassifyOTK`)**: `DESTROY_HERO`, `INFINITE_DMG`, `SINGLE_SRC_GT_20`, `MULTI_SRC_GT_25`.

### FR-3: LadyBugDB Graph & Vector Schema (`graph.db`)
- **Extensions**: Execute `INSTALL vector;` and `LOAD vector;` on open.
- **Node Tables**: `Match`, `ArchetypePair`, `Card`, `State`, `ActionTemplate`.
- **Relationship Tables**: `HAS_STATE`, `NEXT_STATE`, `MATCHUP`, `TOOK_ACTION`, `HAS_CARD_IN_HAND`, `HAS_BOARD_MINION`.
- **Vector Indexes**: `State.state_embedding` (`FLOAT[384]`, cosine, `idx_state_embedding`) and `Card.card_embedding` (`FLOAT[384]`, cosine, `idx_card_embedding`).
- **Domain Port (`GraphStore`)**: `IndexGame`, `FindSimilarActions`, `IndexCards`, and `Close` in `internal/domain`.

### FR-4: LM Studio Vector Embeddings & Deferred Backfill
- OpenAI-compatible HTTP client targeting `http://localhost:1234/v1` with model `mlx-community/embeddinggemma-2-bf16` returning `384`-dim `[]float32` vectors.
- Non-fatal fallback when LM Studio is offline: `games.db` commits succeed with `graph_indexed_at = NULL` and a warning is emitted.
- Automatic deferred backfill queries unindexed games (`graph_indexed_at IS NULL`) and unindexed cards, generates embeddings, indexes into `graph.db`, and marks records indexed.

### FR-5: CLI Monitoring & All-Format Recording
- Preserves `--local-db` on `hscli monitor` and records **all** Hearthstone formats (`STANDARD`, `WILD`, `CASUAL`, `TWIST`, `ARENA`, etc.) without format filtering.
- Updates Bubble Tea monitor TUI status badge to `"ALL FORMATS"` and idle prompt to `"Listening for Hearthstone events..."`.

### FR-6: Hardcoded Patch Compatibility Warning
- Compares hardcoded `CompatibleHearthstonePatch = "31.4"` (`IsPatchCompatible()`) against the detected Hearthstone patch (from logs or HearthstoneJSON) and emits a non-fatal CLI warning on mismatch.

---

## 4. Implementation Summary (`hs-coach-cli` @ `afd9b4a` / `1e8f491`, 30 files, `+2782` / `-143`)

| Area | Implemented Files | Summary |
| :--- | :--- | :--- |
| **Dependencies & Config** | `go.mod`, `go.sum`, `internal/infrastructure/config/{paths,paths_test}.go` | Added `modernc.org/sqlite`; standardized `~/.hscli` (`darwin`) and `%USERPROFILE%\.hscli` (`windows`), `DefaultGamesDBPath()`, `DefaultGraphDBPath()`, `CompatibleHearthstonePatch = "31.4"`, and `IsPatchCompatible()`. |
| **Domain Layer** | `internal/domain/{game,ports,errors}.go` | Added `FormatTwist`/`FormatArena`, `Deck`, `DeckAlias`, `GameRecord`, `RawReplay`, `GameTurn`, `OTKType`, `GraphGameInput`, `StateNode`, `SimilarAction`, `GraphStore`, `EmbeddingClient`, `GameStore`, and sentinel errors. |
| **SQLite Adapter** | `internal/adapter/storage/sqlite/{repository,repository_test}.go` | Pure-Go `games.db` with `WAL` + `foreign_keys = ON`, schema (`decks`, `deck_aliases`, `games`, `raw_replays`, `game_turns`, `cards`, `meta`), indexes, single-`sql.Tx` persistence, and unindexed tracking. |
| **LadyBugDB Adapter** | `internal/adapter/storage/ladybug/{repository,driver_cgo,driver_embedded,repository_test}.go` | Implemented `domain.GraphStore` (`IndexGame`, `FindSimilarActions`, `IndexCards`, `Close`) with `vector` extension, node/rel tables, and `FLOAT[384]` cosine indexes (`ladybug_native`) + pure-Go fallback (`!ladybug_native`). |
| **LM Studio Client** | `internal/adapter/lmstudio/{client,client_test}.go` | OpenAI-compatible `/v1/embeddings` client (`http://localhost:1234/v1`, `mlx-community/embeddinggemma-2-bf16`, 384-dim validation). |
| **Log Watcher** | `internal/adapter/logwatcher/{parser,watcher_test}.go` | All-format parsing, deterministic game ID inputs, turn telemetry, natural opponent deck cards, and patch detection. |
| **Use Cases** | `internal/usecase/{otk,otk_test,backfill,backfill_test,monitor,monitor_test,update_cards,update_cards_test}.go` | `ClassifyOTK`, canonical deck hashing, natural opponent deck filtering, strict SQLite-then-LadyBugDB write ordering, all-format recording, and automatic deferred backfill. |
| **CLI & Composition Root** | `cmd/hscli/main.go`, `internal/adapter/cli/{root,monitor,update}.go`, `internal/adapter/cli/tui/monitor_model.go` | Dual-engine wiring, `--local-db` all-format support, TUI `"ALL FORMATS"` badge, and startup patch compatibility warning. |

---

## 5. QA Review & Verification Results

- **Specification & Clean Architecture Compliance**: All requirements (`FR-1`–`FR-6`) and `FSL-1.1-MIT` headers across all 30 new/modified `.go` files verified **PASS**. `internal/domain` imports only `[context errors time]`; `internal/usecase` imports only stdlib + `internal/domain`.
- **`go test -race ./...`**: **PASS** (all test packages passed: `github`, `hearthstonejson`, `lmstudio`, `logwatcher`, `storage/ladybug`, `storage/sqlite`, `config`, `usecase`).
- **`go vet ./...`**: **PASS** (`exit code 0`).
- **`make build`**: **PASS** (`bin/hscli` built cleanly).
- **`make lint` (`golangci-lint run`)**: **PASS** (`0 issues.`).

---

## 6. Related Architecture Decision Records

- [[architecture/decisions/adr-007-dual-engine-sqlite-ladybugdb-storage|ADR-007: Dual-Engine SQLite + LadyBugDB Local Storage]]
- [[architecture/decisions/adr-008-hscli-data-directory-paths|ADR-008: Standardized ~/.hscli and %USERPROFILE%\.hscli Data Directory]]
- [[architecture/decisions/adr-009-lm-studio-embeddings-and-deferred-backfill|ADR-009: LM Studio 384-Dim Vector Embeddings & Deferred Backfill]]
- [[architecture/decisions/adr-010-all-format-game-recording|ADR-010: All-Format Hearthstone Game Recording]]
- [[architecture/decisions/adr-011-hardcoded-patch-compatibility-warning|ADR-011: Hardcoded Patch Compatibility Warning]]
