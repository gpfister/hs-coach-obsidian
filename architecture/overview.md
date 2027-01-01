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
    INFRA["internal/infrastructure (buildinfo, config/paths)"]
    ADAPTER["internal/adapter (cli/tui, sqlite, ladybug, lmstudio, hearthstonejson, github, logwatcher)"]
    USECASE["internal/usecase (version, monitor, update_cards, self_update, otk, backfill)"]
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
> `internal/domain` and `internal/usecase` MUST NEVER import Cobra, Bubble Tea, HTTP transport packages, SQLite drivers, or LadyBugDB driver packages. All external I/O sits behind domain interfaces in `internal/domain/ports.go`.

---

## 2. Package Responsibilities

| Layer | Package | Responsibilities |
| :--- | :--- | :--- |
| **Domain** | `internal/domain/` | Core entities (`Format`, `Pack`, `Card`, `DeckState`, `GameEvent`, `GameReplay`, `ReleaseInfo`, `VersionInfo`), sentinel errors (`ErrChecksumMismatch`, `ErrNoReleaseFound`, `ErrInvalidFormat`, `ErrCardDBStale`), and port interfaces (`ReplayRepository`, `CardRepository`, `GraphStore`, `EmbeddingClient`, `CardSyncClient`, `LogWatcher`, `ReleaseClient`, `BinaryUpdater`). |
| **Use Case** | `internal/usecase/` | Business logic: `VersionUseCase`, `MonitorUseCase`, `UpdateCardsUseCase`, `SelfUpdateUseCase`, plus planned dual-engine `ClassifyOTK` and deferred backfill orchestration (see [[features/local-dual-engine-game-storage|Local Dual-Engine Game Storage]]). |
| **Adapter** | `internal/adapter/cli/` | Cobra root & subcommands (`help`, `version`, `monitor`, `update cards`, `self-update`) and reusable non-fullscreen Bubble Tea TUI primitives (`tui/monitor_model.go`, `tui/styles.go`). |
| **Adapter** | `internal/adapter/storage/sqlite/` | *(Planned)* Pure-Go `modernc.org/sqlite` WAL-mode repository (`games.db`) for transactional match, deck, turn, raw replay, and card catalog persistence. |
| **Adapter** | `internal/adapter/storage/ladybug/` | Embedded **LadyBugDB** (`github.com/LadybugDB/go-ladybug v0.17.0`) adapter implementing `ReplayRepository`, `CardRepository`, and planned `GraphStore` (`graph.db`) with `driver_cgo.go` and `driver_embedded.go` build isolation. |
| **Adapter** | `internal/adapter/lmstudio/` | *(Planned)* OpenAI-compatible HTTP embedding client (`http://localhost:1234/v1`, `mlx-community/embeddinggemma-2-bf16`, 384-dim `[]float32`). |
| **Adapter** | `internal/adapter/hearthstonejson/` | HTTP client for `api.hearthstonejson.com` implementing `CardSyncClient` with explicit timeouts and context cancellation. |
| **Adapter** | `internal/adapter/github/` | GitHub Releases API client, `checksums.txt` parser, SHA-256 verifier, and OS-safe binary replacement (`ReleaseClient`, `BinaryUpdater`). |
| **Adapter** | `internal/adapter/logwatcher/` | Dynamic `Hearthstone_*/Power.log` session discovery, live restart switching, `GameState`-only filtering, and stateful `Power.log` parser (`LogWatcher`). |
| **Infrastructure** | `internal/infrastructure/` | `-ldflags` build metadata (`buildinfo`) and OS-specific path resolution (`config/paths.go`). |
| **Entrypoint** | `cmd/hscli/main.go` | Composition root wiring infrastructure, adapters, use cases, and Cobra execution. |

---

## 3. Runtime Data Flows

### `hscli monitor --local-db --verbose`
```mermaid
sequenceDiagram
    participant User
    participant TUI as Bubble Tea (Non-Fullscreen)
    participant UC as MonitorUseCase
    participant Watcher as LogWatcher
    participant DB as LadyBugDB (ReplayRepository)

    User->>TUI: hscli monitor --local-db --verbose
    TUI->>UC: Start(ctx)
    loop Log Stream
        Watcher-->>UC: Raw GameEvent
        UC->>UC: Filter Standard Format & Latest Pack
        alt --local-db enabled
            UC->>DB: SaveReplay / AppendEvent
        end
        UC-->>TUI: Emit Filtered Event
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
- [[architecture/decisions/adr-005-sha256-self-update-verification|ADR-005: SHA-256 Self-Update Verification]]
- [[architecture/decisions/adr-006-hearthstone-session-powerlog-parsing|ADR-006: Dynamic Hearthstone Session Discovery & Stateful Power.log Parsing]]
- [[architecture/decisions/adr-007-dual-engine-sqlite-ladybugdb-storage|ADR-007: Dual-Engine SQLite + LadyBugDB Local Storage]]
- [[architecture/decisions/adr-008-hscli-data-directory-paths|ADR-008: Standardized ~/.hscli and %USERPROFILE%\.hscli Data Directory]]
- [[architecture/decisions/adr-009-lm-studio-embeddings-and-deferred-backfill|ADR-009: LM Studio 384-Dim Vector Embeddings & Deferred Backfill]]
- [[architecture/decisions/adr-010-all-format-game-recording|ADR-010: All-Format Hearthstone Game Recording]]
- [[architecture/decisions/adr-011-hardcoded-patch-compatibility-warning|ADR-011: Hardcoded Patch Compatibility Warning]]
