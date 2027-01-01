---
title: "ADR-006: Dynamic Hearthstone Session Discovery & Stateful Power.log Parsing"
status: Accepted
date: 2027-01-01
tags:
  - adr
  - logwatcher
  - hearthstone
  - hs-coach-cli
---

# ADR-006: Dynamic Hearthstone Session Discovery & Stateful `Power.log` Parsing

## Status
**Accepted**

## Context
Hearthstone writes game logs into timestamped per-launch session subdirectories (`<logDir>/Hearthstone_YYYY_MM_DD_HH_MM_SS/Power.log`) rather than a static `<logDir>/Power.log` file. Furthermore, real `Power.log` output emits interleaved `GameState.DebugPrintPower()`, `GameState.DebugPrintGame()`, and `PowerTaskList.DebugPrintPower()` lines where game metadata (`FormatType`, `GameType`), turn numbers (`TAG_CHANGE Entity=GameEntity tag=TURN`), and game lifecycle events (`CREATE_GAME`, `BLOCK_START`, `TAG_CHANGE`) span multiple lines rather than single-line synthetic tokens.

## Decision
Implement **Solution A** strictly within `internal/adapter/logwatcher`:
1. **Dynamic Session Resolution**: Re-scan `logDir` on every poll tick for `Hearthstone_*/Power.log`, selecting the most recent file by modification time descending (lexicographical directory name descending tie-breaker), with fallback to `<logDir>/Power.log`.
2. **Live Restart Switching**: Detect when a newer `Hearthstone_*/Power.log` becomes active, switch `activeLogFile`, reset `offset = 0` and per-game parser state, and emit a status notification.
3. **`GameState`-Only Filtering**: For real `Power.log` lines containing `DebugPrintPower()` or `DebugPrintGame()`, process only `GameState.*` lines and discard `PowerTaskList.*` duplicates.
4. **Stateful Per-Game Tracking**: Maintain `parserState` (`activeReplay`, `activeFormat`, `activeGameType`, `activePack`, `activeTurn`) across lines while preserving the exported `ParseLogLine` signature for synthetic unit-test compatibility.

## Consequences
- **Positive**: `hscli monitor` discovers active Hearthstone sessions automatically on macOS and Windows, handles game restarts seamlessly without restarting `hscli`, avoids duplicate events from `PowerTaskList`, and enforces Clean Architecture by keeping all changes inside `internal/adapter/logwatcher`.
- **Negative**: `Watcher.Watch` performs a lightweight `os.ReadDir` + `os.Stat` on `Hearthstone_*` directories on each poll tick (default `500ms`), and parser state is scoped per `Power.log` stream.
