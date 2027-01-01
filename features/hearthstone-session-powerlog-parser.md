---
title: "Feature: Dynamic Hearthstone Session Discovery & Real Power.log Parsing"
slug: hearthstone-session-powerlog-parser
status: planned
tags:
  - feature
  - specification
  - plan
  - bugfix
  - hs-coach-cli
  - logwatcher
---

# Feature: Dynamic Hearthstone Session Discovery & Real `Power.log` Parsing (`hearthstone-session-powerlog-parser`)

- **Status**: **Planned** (Post-Plan Documentation Hook)
- **Target Repository**: `hs-coach-cli` (`bugfix/hearthstone-session-powerlog-parser` in `hs-coach-cli/.worktrees/hearthstone-session-powerlog-parser`)
- **Approved Specification**: [specification.md](file:///Users/gpfister/.gemini/antigravity-cli/brain/12bd537c-ade0-42d4-aef3-9ecc639df88c/specification.md)
- **Approved Plan**: [plan.md](file:///Users/gpfister/.gemini/antigravity-cli/brain/a08bf57c-1a47-4c0b-85e0-778c57e68652/plan.md)
- **Root-Cause Investigation**: [issue-assessment.md](file:///Users/gpfister/.gemini/antigravity-cli/brain/6e2d8ec8-952c-41d6-a68c-496ed40fdc5a/issue-assessment.md)

---

## 1. Problem Motivation

When running `hscli monitor --local-db --verbose` on macOS or Windows while Hearthstone is active, `hscli` remained stuck in `"Waiting for Hearthstone logs at /Applications/Hearthstone/Logs/Power.log"` and failed to detect `CREATE_GAME` or gameplay events due to two defects in [`watcher.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/adapter/logwatcher/watcher.go):

1. **Hardcoded `Power.log` Path**: `Watcher.Watch` checked only `<logDir>/Power.log`, whereas Hearthstone writes logs into timestamped per-launch session subdirectories (`<logDir>/Hearthstone_YYYY_MM_DD_HH_MM_SS/Power.log`).
2. **Synthetic-Only Log Parser**: `ParseLogLine` and `detectEventType` expected synthetic test tokens (`TURN_START`, `CARD_DRAWN`, `CARD_PLAYED`, `GAME_END`) and single-line `FormatType=`/`ReplayID=` attributes rather than real Hearthstone `Power.log` output (`GameState.DebugPrintPower()`, `GameState.DebugPrintGame()`, `TAG_CHANGE`, `BLOCK_START`, and `PowerTaskList` duplicates).

---

## 2. Architecture & Processing Flow

```mermaid
flowchart TD
    Tick["Poll Tick in Watcher.Watch"] --> Scan["Scan logDir for Hearthstone_*/Power.log"]
    Scan -->|"Found session(s)"| SelectLatest["Select most recent Power.log (mtime desc, name desc)"]
    Scan -->|"None found"| Fallback["Check direct logDir/Power.log"]
    Fallback -->|"Present"| UseDirect["Use logDir/Power.log"]
    Fallback -->|"Missing"| Wait["Emit Waiting status (once per waiting state)"]
    SelectLatest --> SwitchCheck{"Changed from activeLogFile?"}
    UseDirect --> SwitchCheck
    SwitchCheck -->|"Yes"| ResetState["Reset offset=0 & parserState; emit Connected status"]
    SwitchCheck -->|"No"| TruncCheck{"info.Size() < offset?"}
    ResetState --> ReadLines["Read complete newline-terminated lines"]
    TruncCheck -->|"Yes"| ResetOffset["Reset offset=0"]
    TruncCheck -->|"No"| ReadLines
    ResetOffset --> ReadLines
    ReadLines --> Filter{"Contains DebugPrintPower() or DebugPrintGame()?"}
    Filter -->|"No (Synthetic)"| Synthetic["Parse synthetic tokens (backwards compatible)"]
    Filter -->|"Yes (PowerTaskList / other)"| Discard["Discard duplicate/non-GameState line"]
    Filter -->|"Yes (GameState)"| GameState["Update parserState & emit mapped GameEvent"]
```

---

## 3. Functional Requirements Summary

1. **FR-1 — Dynamic `Hearthstone_*` Session Directory Discovery & Live Switching**:
   - Scan `logDir` on every poll tick for `<logDir>/Hearthstone_*/Power.log` (ignoring empty `Hearthstone_*` directories without `Power.log`).
   - Select the most recent `Power.log` ordered by modification time descending (with lexicographical directory name descending as tie-breaker).
   - Fall back to `<logDir>/Power.log` if no `Hearthstone_*/Power.log` exists.
   - Switch `activeLogFile` dynamically on Hearthstone restart, resetting `offset = 0`, resetting per-game state, and emitting `"Connected to Hearthstone log <newPath>"`.
   - Handle file truncation (`info.Size() < offset` resets `offset = 0`) and partial-line EOF writes without advancing `offset` past incomplete lines.
2. **FR-2 — Real `Power.log` Stream Filtering & Deduplication**:
   - Process **only** `GameState.DebugPrintPower()` and `GameState.DebugPrintGame()` lines when `DebugPrintPower()` or `DebugPrintGame()` is present; discard `PowerTaskList.DebugPrintPower()` duplicates.
   - Preserve synthetic test line parsing when neither marker is present.
3. **FR-3 — Stateful Per-Game Tracking**:
   - Maintain `parserState` (`activeReplay`, `activeFormat`, `activeGameType`, `activePack`, `activeTurn`, `replaySeq`).
   - Auto-generate unique `ReplayID` on `CREATE_GAME` unless explicitly present.
   - Update `activeFormat` and `activeGameType` from `GameState.DebugPrintGame()` (`FT_STANDARD`/`FT_WILD`/`FT_CASUAL`, `GT_CASUAL` -> `domain.FormatCasual`).
4. **FR-4 — Real `Power.log` Event Mapping**:
   - `GameState.DebugPrintPower() - CREATE_GAME` -> `domain.EventGameStart`
   - `GameState.DebugPrintGame()` (`FormatType=` / `GameType=`) -> metadata update only (no standalone event)
   - `TAG_CHANGE Entity=GameEntity tag=TURN value=<N>` -> `domain.EventTurnStart` (`Turn: N`)
   - `BLOCK_START BlockType=PLAY ...` -> `domain.EventCardPlayed`
   - `TAG_CHANGE ... tag=ZONE value=HAND` -> `domain.EventCardDrawn`
   - `TAG_CHANGE Entity=GameEntity tag=STATE value=COMPLETE` -> `domain.EventGameEnd`
   - Preserve `DECK_UPDATED` and synthetic tokens for backwards compatibility.

---

## 4. Implementation Breakdown (`hs-coach-cli`)

| Step | Target File | Scope |
| :--- | :--- | :--- |
| **Step 1** | [`internal/adapter/logwatcher/watcher.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/adapter/logwatcher/watcher.go) | `resolveActiveLogFile`, live session switching, truncation & partial-line EOF handling |
| **Step 2** | `internal/adapter/logwatcher/` (`watcher.go` / `parser.go`) | `parserState`, `GameState`-only filtering, `DebugPrintGame()` metadata tracking, real `Power.log` event mapping, backwards-compatible `ParseLogLine` |
| **Step 3** | [`internal/adapter/logwatcher/watcher_test.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/adapter/logwatcher/watcher_test.go) | Unit tests for `AC-1`..`AC-7`, empty `Hearthstone_*` dir, live restart switching, deduplication, format/gameType exclusion, and partial-line EOF |

### Planned Verification Commands
```bash
go test -v -race ./...
golangci-lint run
make build
```

- **Local Deployment**: Not Required (CLI application with no local deployment targets).

---

## 5. Edge Cases & Acceptance Criteria

- **Edge Cases**: Hearthstone restart during monitoring, `PowerTaskList` duplicate lines, empty `Hearthstone_*` directory before `Power.log` creation, partial-line EOF writes, `GT_CASUAL`/`FT_WILD`/`FT_CASUAL` exclusion, and synthetic unit-test compatibility.
- **Acceptance Criteria (`AC-1`–`AC-7`)**: Verified via unit tests in `internal/adapter/logwatcher/watcher_test.go` and full `go test -v -race ./...` execution.

---

## 6. Related Notes
- [[architecture/decisions/adr-006-hearthstone-session-powerlog-parsing|ADR-006: Dynamic Hearthstone Session Discovery & Stateful Power.log Parsing]]
- [[architecture/overview|System & Clean Architecture Overview]]
- [[projects/hs-coach-cli|hs-coach-cli (`hscli`)]]
- [[git-status|Workspace Git Status & Branch Topology]]
