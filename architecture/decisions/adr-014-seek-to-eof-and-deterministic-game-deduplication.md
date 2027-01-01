---
title: "ADR-014: Seek-to-EOF Initial Attach & Deterministic Game Deduplication"
status: Accepted
date: 2027-01-01
tags:
  - adr
  - logwatcher
  - deduplication
  - reliability
  - hs-coach-cli
---

# ADR-014: Seek-to-EOF Initial Attach & Deterministic Game Deduplication

## Status
**Accepted**

## Context
In `hs-coach-cli` (`hscli monitor`), `logwatcher.Watcher.Watch` previously initialized `offset = 0` whenever attaching to a `Power.log` file. When `hscli monitor` started against an existing Hearthstone session `Power.log` containing previously played games, `Watcher.Watch` re-parsed the entire file, emitted historical `GameEvent`s to the Bubble Tea TUI, and triggered `MonitorUseCase` persistence again.

Additionally, when `ReplayID=` was absent in `Power.log`, the parser and `MonitorUseCase.recordEvent` generated non-deterministic fallback identifiers (`live-<unixnano>-<seq>` and `match-<unixnano>`). Re-parsing or flushing the same match produced distinct `game_id` values, causing duplicate rows in `games.db`.

## Decision
1. **Initial Attach Seek-to-EOF (`O(1)`)**:
   - `Watcher.Watch` tracks `initialAttachPending` state at startup.
   - When attaching to a pre-existing `Power.log` during the initial poll, `Watcher.Watch` stats the file and sets `offset = info.Size()` (equivalent to `io.SeekEnd`) before reading lines, skipping historical games without loading them into memory.
2. **New Session Folders Read from Offset `0`**:
   - Once `initialAttachPending` is cleared, any newly created `Hearthstone_*` directory or `Power.log` (`resolved != activeLogFile`) is read from `offset = 0`.
   - Existing log truncation handling (`info.Size() < offset` -> `offset = 0`) is preserved.
3. **Deterministic Game ID & Idempotent Persistence**:
   - Remove non-deterministic `match-<unixnano>` and `live-<unixnano>-<seq>` fallback IDs.
   - When `ReplayID` is absent, `MonitorUseCase.recordEvent` derives a deterministic `game_id` via `DeterministicGameID` from stable match attributes (session/start timestamp, player/opponent identifiers, format/pack code, and initial event) and associates subsequent events of that in-progress match until `EventGameEnd` or flush.
   - `internal/adapter/storage/sqlite` (`SaveGame`) enforces idempotent persistence (`INSERT OR IGNORE` / `ON CONFLICT`) so re-processing the same `game_id` results in a single row in `games.db`.

## Consequences
- **Positive**:
  - `hscli monitor` starts cleanly with zero past-game noise in the TUI and zero duplicate game records in `games.db`.
  - Startup seek-to-EOF is `O(1)` regardless of `Power.log` size.
  - Live Hearthstone restarts (new `Hearthstone_*` folder) still capture all games from line 1.
- **Negative**:
  - Games that finished *before* `hscli monitor` was launched are intentionally not backfilled from `Power.log`.
  - A match already in progress when `hscli monitor` attaches mid-game will not have its earlier turn lines parsed.

## Related
- [[features/hscli-reliability-signing|Feature: hscli Reliability, Log Path Flag, Code Signing & Test Isolation]]
- [[architecture/decisions/adr-006-hearthstone-session-powerlog-parsing|ADR-006: Dynamic Hearthstone Session Discovery & Stateful Power.log Parsing]]
- [[architecture/decisions/adr-007-dual-engine-sqlite-ladybugdb-storage|ADR-007: Dual-Engine SQLite + LadyBugDB Local Storage]]
