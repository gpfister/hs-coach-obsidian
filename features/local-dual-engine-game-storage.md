---
title: "Feature: Local Dual-Engine Game Storage"
slug: local-dual-engine-game-storage
status: planned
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

- **Status**: **Planned** (Post-Plan Documentation Hook)
- **Target Repository**: `hs-coach-cli` (`feature/local-dual-engine-game-storage`, worktree `hs-coach-cli/.worktrees/local-dual-engine-game-storage`)
- **Approved Specification**: [specification.md](file:///Users/gpfister/.gemini/antigravity/brain/0a3521bc-0442-4d3a-9e24-a96ccf65b999/specification.md)
- **Approved Plan**: [plan.md](file:///Users/gpfister/.gemini/antigravity/brain/0a3521bc-0442-4d3a-9e24-a96ccf65b999/plan.md)
- **Design Resources**: `N/A — Non-UI task (CLI + non-fullscreen Bubble Tea terminal output only)`
- **Local Deployment**: Not Required (standalone local CLI binary)

---

## 1. Problem Motivation

Previously, `hs-coach-cli` persisted replays and card metadata solely into an embedded LadyBugDB instance and restricted `hscli monitor` recording to Standard format games. To support rich relational querying, canonical deck deduplication, turn-by-turn telemetry, full card catalog storage, and semantic similarity search over game states and cards—without risking data loss when local embedding inference is offline—`hs-coach-cli` introduces a **dual-engine local storage architecture**:

1. **SQLite (`games.db`)**: Durable, transactional system of record for canonicalized decks, matches, compressed raw replays, turn-by-turn telemetry, OTK classifications, and the full Hearthstone card catalog.
2. **LadyBugDB (`graph.db`)**: Analytical graph and vector similarity engine (`State` and `Card` 384-dimensional cosine embeddings via local LM Studio).

In addition, `hscli monitor --local-db` is expanded to record **all Hearthstone formats**, automatically backfills unindexed games/cards into `graph.db` when LM Studio becomes reachable, and emits a non-fatal compatibility warning when Hearthstone updates beyond the hardcoded compatible patch.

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
- **Data Directory**: `~/.hscli` on macOS/Unix (`darwin`) and `%USERPROFILE%\.hscli` on Windows (`windows`), resolved via `internal/infrastructure/config/paths.go`.
- **SQLite (`<data_dir>/games.db`)**: Pure-Go `modernc.org/sqlite` (no CGO required), initialized with `PRAGMA journal_mode = WAL;` and `PRAGMA foreign_keys = ON;`.
- **LadyBugDB (`<data_dir>/graph.db`)**: Preserves build-tag isolation (`cgo && ladybug_native` using `github.com/LadybugDB/go-ladybug`, and `!ladybug_native` pure-Go fallback for cross-platform CI/tests).
- **Primary Key (`game_id`)**: UUIDv4 or deterministic SHA-256 hex digest of `(start_ts, friendly_account_hi_lo, opponent_battletag, first_turn_seed)`.
- **Strict Write Ordering**: Commit to `games.db` inside a single `sql.Tx` first -> execute graph ETL + vector indexing into `graph.db` -> update `games.graph_indexed_at` in `games.db`.

### FR-2: SQLite Relational Schema (`games.db`)
- **Tables**: `decks` (canonical SHA-256 of sorted card list/deckstring), `deck_aliases`, `games`, `raw_replays` (`zstd`, `gzip`, or `none` compression), `game_turns` (including generated `mana_wasted`), and `cards` (with unindexed/sync tracking for deferred `graph.db` vector indexing).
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

### FR-6: Hardcoded Patch Compatibility Warning
- Compares hardcoded `CompatibleHearthstonePatch` (release-notes format) against the detected Hearthstone patch (from logs or HearthstoneJSON) and emits a non-fatal CLI warning on mismatch.

---

## 4. Implementation Plan Breakdown

| Step | Scope | Key Files |
| :--- | :--- | :--- |
| **1. Dependencies & Config** | Add `modernc.org/sqlite`; update `DataDirForOS` (`~/.hscli`, `%USERPROFILE%\.hscli`), DB path helpers, `CompatibleHearthstonePatch`. | `go.mod`, `internal/infrastructure/config/paths.go` |
| **2. Domain Layer** | Expand `Format`, add `Deck`, `DeckAlias`, `GameRecord`, `RawReplay`, `GameTurn`, `OTKType`, `GraphStore`, `EmbeddingClient`, sentinel errors. | `internal/domain/{game,ports,errors}.go` |
| **3. SQLite Adapter** | Implement WAL-mode `games.db` repository, migrations, single-`sql.Tx` persistence, unindexed game/card queries. | `internal/adapter/storage/sqlite/repository.go` |
| **4. LadyBugDB Adapter** | Implement `GraphStore` in `driver_cgo.go` (`vector` extension, nodes/edges, 384-dim cosine indexes) and `driver_embedded.go` (`!ladybug_native` fallback). | `internal/adapter/storage/ladybug/{repository,driver_cgo,driver_embedded}.go` |
| **5. LM Studio Client** | OpenAI-compatible `/v1/embeddings` client with `384`-dim validation and `ErrEmbeddingUnavailable`. | `internal/adapter/lmstudio/client.go` |
| **6. Log Watcher & Metadata** | Multi-format parsing, deterministic `game_id` inputs, turn telemetry, `CREATOR`/`CREATOR_DBID` filtering, patch detection. | `internal/adapter/logwatcher/{parser,watcher}.go`, `internal/adapter/hearthstonejson/client.go` |
| **7. Use Cases** | `ClassifyOTK`, canonical deck hashing, deferred `backfill.go`, all-format `MonitorUseCase`, `UpdateCardsUseCase`. | `internal/usecase/{otk,backfill,monitor,update_cards}.go` |
| **8. CLI & Wiring** | Wire `games.db`, `graph.db`, `lmstudio` client in `cmd/hscli/main.go`; update `--local-db` help and startup patch warning. | `cmd/hscli/main.go`, `internal/adapter/cli/{root,monitor,update}.go` |

---

## 5. Related Architecture Decision Records

- [[architecture/decisions/adr-007-dual-engine-sqlite-ladybugdb-storage|ADR-007: Dual-Engine SQLite + LadyBugDB Local Storage]]
- [[architecture/decisions/adr-008-hscli-data-directory-paths|ADR-008: Standardized ~/.hscli and %USERPROFILE%\.hscli Data Directory]]
- [[architecture/decisions/adr-009-lm-studio-embeddings-and-deferred-backfill|ADR-009: LM Studio 384-Dim Vector Embeddings & Deferred Backfill]]
- [[architecture/decisions/adr-010-all-format-game-recording|ADR-010: All-Format Hearthstone Game Recording]]
- [[architecture/decisions/adr-011-hardcoded-patch-compatibility-warning|ADR-011: Hardcoded Patch Compatibility Warning]]
