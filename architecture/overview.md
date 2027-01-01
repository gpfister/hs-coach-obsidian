---
title: System & Clean Architecture Overview
tags:
  - architecture
  - clean-architecture
  - hs-coach-cli
---

# System & Clean Architecture Overview

`hs-coach-cli` (`hscli`) follows **Clean Architecture** (`go-clean-architecture`) to enforce strict separation of concerns, testability, and zero framework leakage into business logic.

---

## 1. Layer Dependency Diagram

Dependencies point strictly **inward** toward `internal/domain`:

```mermaid
flowchart LR
    CMD["cmd/hscli/main.go (Composition Root)"]
    INFRA["internal/infrastructure (buildinfo, config/paths, config/toml)"]
    ADAPTER["internal/adapter (cli/tui, sqlite, ladybug, lmstudio, hearthstonejson, github, logwatcher)"]
    USECASE["internal/usecase (version, monitor, update_cards, self_update, purge_data, otk, backfill)"]
    DOMAIN["internal/domain (entities, errors, ports)"]

    CMD --> INFRA
    CMD --> ADAPTER
    CMD --> USECASE
    INFRA --> DOMAIN
    ADAPTER --> USECASE
    ADAPTER --> DOMAIN
    USECASE --> DOMAIN
```

> [!IMPORTANT]
> `internal/domain` and `internal/usecase` MUST NEVER import Cobra, Bubble Tea, HTTP transport packages, SQLite drivers, TOML parsers, or LadyBugDB driver packages. All external I/O sits behind domain interfaces in `internal/domain/ports.go`.

---

## 2. Package Responsibilities

| Layer | Package | Responsibilities |
| :--- | :--- | :--- |
| **Domain** | `internal/domain/` | Core entities (`Format`, `Pack`, `Card`, `Deck`, `DeckAlias`, `GameRecord`, `RawReplay`, `GameTurn`, `OTKType`, `GraphGameInput`, `StateNode`, `SimilarAction`, `GameEvent`, `GameReplay`, `ReleaseInfo`, `VersionInfo`, `EmbeddingDimensions = 768`), sentinel errors (`ErrChecksumMismatch`, `ErrSignatureInvalid`, `ErrNoReleaseFound`, `ErrInvalidFormat`, `ErrCardDBStale`, `ErrEmbeddingUnavailable`, `ErrInvalidEmbeddingDimension`), and port interfaces (`ReplayRepository`, `CardRepository`, `GameStore`, `GraphStore`, `EmbeddingClient`, `CardSyncClient`, `LogWatcher`, `ReleaseClient`, `BinaryUpdater`, `SignatureVerifier`). |
| **Use Case** | `internal/usecase/` | Business logic: `VersionUseCase`, `MonitorUseCase` (all-format recording, deterministic game ID deduplication, strict SQLite-then-LadyBugDB persistence, deferred backfill trigger), `UpdateCardsUseCase` (freshness check + SQLite/graph sync), `SelfUpdateUseCase` (SHA-256 + `SignatureVerifier` enforcement), `PurgeDataUseCase` (idempotent removal of `games.db`, `-wal`, `-shm`, and `graph.db/`), `ClassifyOTK`, canonical deck hashing, and deferred backfill orchestration (`backfill.go`). |
| **Adapter** | `internal/adapter/cli/` | Cobra root & subcommands (`help`, `version`, `config`, `monitor` with `--hearthstone-log-path`, `update cards`, `self-update`, `purge-data` with `--yes`/`-y`/`--force`), persistent `--config`, `--openai-api-url`, and `--embedding-model` flags, `PersistentPreRunE` precedence resolution (`CLI flag > config.toml > built-in default`), scoped startup `/models` and patch compatibility checks, and reusable non-fullscreen Bubble Tea TUI primitives (`tui/monitor_model.go`, `tui/styles.go`). |
| **Adapter** | `internal/adapter/storage/sqlite/` | Pure-Go `modernc.org/sqlite` WAL-mode repository (`games.db`) for transactional, idempotent match, deck, turn, raw replay, and card catalog persistence. |
| **Adapter** | `internal/adapter/storage/ladybug/` | Embedded **LadyBugDB** (`github.com/LadybugDB/go-ladybug v0.17.0`) adapter implementing `ReplayRepository`, `CardRepository`, and `GraphStore` (`graph.db`) with `driver_cgo.go` (`vector` extension, `FLOAT[768]` cosine indexes) and `driver_embedded.go` (`!ladybug_native` fallback) build isolation. |
| **Adapter** | `internal/adapter/lmstudio/` | OpenAI-compatible HTTP embedding client (`http://localhost:1234/v1` default, `SetBaseURL`, `SetModel`, `text-embedding-embeddinggemma-300m` default, 768-dim `[]float32`, 2s `/models` `CheckModelAvailability`, bounded 512-byte `extractErrorDetail` HTTP error surfacing). |
| **Adapter** | `internal/adapter/hearthstonejson/` | HTTP client for `api.hearthstonejson.com` implementing `CardSyncClient` with explicit timeouts and context cancellation. |
| **Adapter** | `internal/adapter/github/` | GitHub Releases API client, `checksums.txt` parser, SHA-256 verifier, OS-native `OSSignatureVerifier` (`codesign` / Authenticode), and OS-safe binary replacement (`ReleaseClient`, `BinaryUpdater`, `SignatureVerifier`). |
| **Adapter** | `internal/adapter/logwatcher/` | Dynamic `Hearthstone_*/Power.log` session discovery, initial attach seek-to-EOF (`O(1)`), live restart switching, `GameState`-only filtering, all-format stateful `Power.log` parser (`LogWatcher`), and patch detection. |
| **Infrastructure** | `internal/infrastructure/` | `-ldflags` build metadata (`buildinfo`), OS-specific path resolution (`config/paths.go`, `~/.hscli` / `%USERPROFILE%\.hscli`, `~/.config/hscli/config.toml` / `%USERPROFILE%\.config\hscli\config.toml`, `CompatibleHearthstonePatch`), and TOML config parsing & template generation (`config/toml.go`). |
| **Entrypoint** | `cmd/hscli/main.go` | Composition root wiring infrastructure, adapters, use cases, and Cobra execution (bypassing SQLite/LadyBugDB opens when `isPurgeDataInvocation` matches `purge-data`). |

---

## 3. Runtime Data Flows

### `hscli monitor --local-db --verbose`
```mermaid
sequenceDiagram
    participant User
    participant TUI as Bubble Tea (Non-Fullscreen)
    participant UC as MonitorUseCase
    participant Watcher as LogWatcher
    participant SQL as SQLite (games.db)
    participant LMS as LM Studio (1234/v1)
    participant LBG as LadyBugDB (graph.db)

    User->>TUI: hscli monitor --local-db --verbose
    TUI->>UC: Start(ctx)
    loop Log Stream (All Formats)
        Watcher-->>UC: Raw GameEvent
        alt --local-db enabled & Game Complete
            UC->>SQL: Commit tx (decks, games, raw_replays, game_turns)
            UC->>LMS: Request 768-dim embeddings
            alt LM Studio Reachable
                LMS-->>UC: 768-dim float32 vectors
                UC->>LBG: GraphStore.IndexGame
                UC->>SQL: Set games.graph_indexed_at
            else LM Studio Offline
                UC-->>TUI: Emit non-fatal warning (deferred backfill)
            end
        end
        UC-->>TUI: Emit Event
        TUI-->>User: Render Scrollback Row
    end
    User->>TUI: Ctrl+C / q
    TUI->>UC: Cancel ctx
```

---

## 4. Architecture Decision Records
- [[architecture/decisions/adr-001-clean-architecture|ADR-001: Clean Architecture Layering]]
- [[architecture/decisions/adr-002-fsl-1.1-mit-licensing|ADR-002: FSL-1.1-MIT Licensing & Copyright Headers]]
- [[architecture/decisions/adr-003-embedded-ladybugdb|ADR-003: Embedded LadyBugDB Storage]]
- [[architecture/decisions/adr-004-non-fullscreen-bubble-tea|ADR-004: Non-Fullscreen Bubble Tea Terminal UI]]
- [[architecture/decisions/adr-012-lmstudio-openai-api-url-and-startup-check|ADR-012: LM Studio Default Model, --openai-api-url Flag & Startup Model Check]]
- [[architecture/decisions/adr-014-seek-to-eof-and-deterministic-game-deduplication|ADR-014: Seek-to-EOF Initial Attach & Deterministic Game Deduplication]]
- [[architecture/decisions/adr-015-os-native-code-signing-and-signature-verification|ADR-015: OS-Native Code Signing & Self-Update Signature Verification]]
- [[architecture/decisions/adr-016-toml-configuration-and-precedence|ADR-016: TOML Configuration File, Precedence & hscli config]]
- [[architecture/decisions/adr-017-lmstudio-default-model-300m-and-error-surfacing|ADR-017: LM Studio text-embedding-embeddinggemma-300m Default & Bounded HTTP Error-Body Surfacing]]
- [[architecture/decisions/adr-018-768-dim-vectors-and-purge-data|ADR-018: 768-Dimensional Vector Embeddings Without Auto-Migration & hscli purge-data]]
