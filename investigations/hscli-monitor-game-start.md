---
title: "Investigation: hscli monitor Did Not Detect Game Start"
slug: investigate-hscli-monitor-game-start
status: Resolved
resolution: Solution A implemented and merged in hs-coach-cli PR #2 (9fd4f9e)
repository: hs-coach-cli
date: 2027-01-01
tags:
  - investigation
  - bugfix
  - logwatcher
  - hs-coach-cli
---

# Investigation: `hscli monitor` Did Not Detect Game Start

> [!NOTE]
> **Resolution Status**: **Resolved** — **Solution A** was implemented and merged in `hs-coach-cli` PR #2 (`9fd4f9e`, `fix(logwatcher): add dynamic Hearthstone_* session discovery and real Power.log parser`, `c2d3fd5`). See [[features/hearthstone-session-powerlog-parser|Dynamic Hearthstone Session Discovery & Real Power.log Parsing]] and [[architecture/decisions/adr-006-hearthstone-session-powerlog-parsing|ADR-006]].

---

## 1. Executive Summary

When running `hscli monitor --local-db --verbose` on macOS while Hearthstone is running, `hscli` remained stuck in `"Waiting for Hearthstone logs at /Applications/Hearthstone/Logs/Power.log"` and never detected `CREATE_GAME` or subsequent game events.

---

## 2. Root Cause Analysis (Evidence-Backed)

### Primary Root Cause: Hardcoded `Power.log` Path Ignored Hearthstone Session Subdirectories
- **Observed on Disk**: Hearthstone writes logs into timestamped per-launch session subdirectories under `/Applications/Hearthstone/Logs/`, e.g.:
  - `/Applications/Hearthstone/Logs/Hearthstone_2027_01_01_13_08_24/Power.log` (3.98 MB active log)
  - `/Applications/Hearthstone/Logs/Hearthstone_2027_01_01_13_08_24/Decks.log`
  - `/Applications/Hearthstone/Logs/Hearthstone_2027_01_01_13_08_24/LoadingScreen.log`
- **Code Defect**: In [watcher.go](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/adapter/logwatcher/watcher.go#L49) (prior to PR #2), `Watcher.Watch` hardcoded:
  ```go
  logFile := filepath.Join(logDir, "Power.log")
  ```
  Because `/Applications/Hearthstone/Logs/Power.log` does not exist, `os.Stat(logFile)` always returned `os.IsNotExist(err)` and `Watcher.Watch` never discovered the active `Hearthstone_YYYY_MM_DD_HH_MM_SS/Power.log` file.

### Secondary Root Causes: Real `Power.log` Syntax vs. Synthetic Parser Tokens
Even once `Power.log` was located, inspecting `/Applications/Hearthstone/Logs/Hearthstone_2027_01_01_13_08_24/Power.log` revealed that `ParseLogLine` in [watcher.go](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/adapter/logwatcher/watcher.go#L156-L246) expected synthetic tokens rather than real Hearthstone log lines:
1. **`CREATE_GAME` & Format/GameType Separation**:
   - `Power.log` emits `GameState.DebugPrintPower() - CREATE_GAME` (line 4) and `PowerTaskList.DebugPrintPower() -     CREATE_GAME` (line 524), while `GameType=GT_RANKED` and `FormatType=FT_STANDARD` are emitted on separate `GameState.DebugPrintGame()` lines (lines 510–511).
   - `ParseLogLine` assumed `FormatType=` / `ReplayID=` appeared on or before the event line and would emit duplicate `EventGameStart` events for both `GameState` and `PowerTaskList` blocks.
2. **Event Token Mismatches**:
   - `detectEventType` checked for `TURN_START`, `CARD_DRAWN`, `CARD_PLAYED`, `DECK_UPDATED`, `GAME_END`.
   - Real `Power.log` emits `TAG_CHANGE Entity=GameEntity tag=TURN value=<N>`, `BLOCK_START BlockType=PLAY`, `TAG_CHANGE ... tag=ZONE value=HAND|PLAY|GRAVEYARD`, `TAG_CHANGE Entity=GameEntity tag=STATE value=COMPLETE`, etc., while deck changes appear in `Decks.log`.

---

## 3. Evaluated Solutions & Decision

### Solution A: Dynamic Session Directory Discovery + Real `Power.log` Parser (Selected & Implemented)
1. **Session Directory Resolution in `Watcher.Watch`**:
   - Scan `logDir` for direct `Power.log` (preserving backwards compatibility with unit tests / custom `--log-dir`) **and** `Hearthstone_*` subdirectories, selecting the most recently modified/named session directory containing `Power.log`.
   - On each poll tick, re-check for newer `Hearthstone_*` session directories so restarting Hearthstone automatically switches tailing to the new session's `Power.log`.
2. **Real `Power.log` Parsing in `logwatcher`**:
   - Filter to `GameState.DebugPrintPower()` / `GameState.DebugPrintGame()` (avoiding `PowerTaskList` duplicates).
   - Track per-game state (`FormatType`, `GameType` to exclude `GT_CASUAL` / `FT_WILD` / `FT_CASUAL`, active `ReplayID` generated per `CREATE_GAME`).
   - Support both real Hearthstone `Power.log` lines (`CREATE_GAME`, `GameState.DebugPrintGame()`, `TAG_CHANGE Entity=GameEntity tag=TURN value=...`, `TAG_CHANGE ... tag=STATE value=COMPLETE`, `BLOCK_START BlockType=PLAY` / `cardId=`) and existing test formats.
- **Pros**: Works out-of-the-box with live Hearthstone on macOS and Windows; handles game restarts; preserves existing Clean Architecture boundaries and unit tests.
- **Cons**: Requires careful regex/stateful parsing and unit tests using real `Power.log` fixtures.

### Solution B: Minimal Session Directory Fix Only (Rejected)
- Update `Watcher.Watch` only to resolve the latest `Hearthstone_*/Power.log`.
- **Pros**: Smallest diff.
- **Cons**: `hscli monitor` would connect to `Power.log` and detect `CREATE_GAME`, but would still miss `TURN`, `CARD_DRAWN`, `CARD_PLAYED`, and `GAME_END` events and emit duplicate `CREATE_GAME` events.

---

## 4. Remediation & Cross-References
- **Approved Assessment Source**: [issue-assessment.md](file:///Users/gpfister/.gemini/antigravity-cli/brain/6e2d8ec8-952c-41d6-a68c-496ed40fdc5a/issue-assessment.md)
- **Implementation**: Merged in `hs-coach-cli` PR #2 (`9fd4f9e` / `c2d3fd5`)
- **Feature Spec**: [[features/hearthstone-session-powerlog-parser|Dynamic Hearthstone Session Discovery & Real Power.log Parsing]]
- **ADR**: [[architecture/decisions/adr-006-hearthstone-session-powerlog-parsing|ADR-006: Dynamic Hearthstone Session Discovery & Stateful Power.log Parsing]]
