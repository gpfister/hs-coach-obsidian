---
title: "ADR-007: Dual-Engine SQLite + LadyBugDB Local Storage"
status: Accepted
date: 2027-01-01
tags:
  - adr
  - storage
  - sqlite
  - ladybugdb
  - hs-coach-cli
---

# ADR-007: Dual-Engine SQLite + LadyBugDB Local Storage

## Status
**Accepted** (Extends [[architecture/decisions/adr-003-embedded-ladybugdb|ADR-003: Embedded LadyBugDB Storage]])

## Context
Relying solely on embedded LadyBugDB for both transactional match persistence and analytical graph/vector queries couples durable replay recording to embedding availability and lacks native relational indexing for canonical deck deduplication, turn-by-turn telemetry, and compressed raw replay storage. Additionally, CI runners and cross-platform builds without CGO require a reliable local storage engine that compiles everywhere.

## Decision
Adopt a **dual-engine local storage architecture** inside `hs-coach-cli`:
1. **SQLite (`games.db`)** via pure-Go `modernc.org/sqlite` (initialized with `PRAGMA journal_mode = WAL;` and `PRAGMA foreign_keys = ON;`) serves as the transactional system of record for `decks`, `deck_aliases`, `games`, `raw_replays`, `game_turns` (including generated `mana_wasted`), and `cards`.
2. **LadyBugDB (`graph.db`)** behind the `domain.GraphStore` port serves as the analytical graph and 384-dimensional cosine vector similarity engine (`Match`, `ArchetypePair`, `Card`, `State`, `ActionTemplate` nodes and `HAS_STATE`, `NEXT_STATE`, `MATCHUP`, `TOOK_ACTION`, `HAS_CARD_IN_HAND`, `HAS_BOARD_MINION` relationships), preserving `cgo && ladybug_native` vs. `!ladybug_native` build-tag isolation.
3. **Strict Write Ordering**: Always commit match, deck, turn, and raw replay records to `games.db` inside a single `sql.Tx` first, then run graph ETL and vector indexing into `graph.db`, and finally update `games.graph_indexed_at` in `games.db`.

## Consequences
- **Positive**: Zero data loss if graph/embedding indexing fails or is offline; fast relational queries and canonical deck deduplication in WAL-mode SQLite; full CGO-free testability for `games.db` and `!ladybug_native` fallback across macOS, Linux, and Windows.
- **Negative**: Requires coordinating two local database files (`games.db` and `graph.db`) and maintaining idempotent `graph_indexed_at` synchronization between them.
