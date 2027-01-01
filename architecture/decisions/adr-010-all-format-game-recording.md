---
title: "ADR-010: All-Format Hearthstone Game Recording"
status: Accepted
date: 2027-01-01
tags:
  - adr
  - monitor
  - hearthstone
  - hs-coach-cli
---

# ADR-010: All-Format Hearthstone Game Recording

## Status
**Accepted**

## Context
`hscli monitor --local-db` previously filtered out non-Standard games and non-latest-pack events. Players and coaching workflows also play Wild, Casual, Twist, Arena, and other Hearthstone formats and expect `hscli monitor --local-db` to capture complete local match history across all formats.

## Decision
Remove Standard-only and latest-pack event filtering in `MonitorUseCase` and `internal/adapter/logwatcher` so that `hscli monitor --local-db` records **all** Hearthstone game formats (`STANDARD`, `WILD`, `CASUAL`, `TWIST`, `ARENA`, etc.) into `games.db` and `graph.db`, preserving the format identifier on each `GameRecord`.

## Consequences
- **Positive**: Complete local match history across all game modes; format-specific filtering can be performed at query time in SQLite or LadyBugDB without losing data.
- **Negative**: Slightly higher local storage growth for players who play many non-Standard games, mitigated by `zstd`/`gzip` compression in `raw_replays`.
