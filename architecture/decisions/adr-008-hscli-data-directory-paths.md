---
title: "ADR-008: Standardized ~/.hscli and %USERPROFILE%\\.hscli Data Directory"
status: Accepted
date: 2027-01-01
tags:
  - adr
  - configuration
  - paths
  - hs-coach-cli
---

# ADR-008: Standardized `~/.hscli` and `%USERPROFILE%\.hscli` Data Directory

## Status
**Accepted**

## Context
Previously, `internal/infrastructure/config/paths.go` resolved OS-specific data directories under `.hs-coach-cli` / `%LOCALAPPDATA%\hs-coach-cli`. With the introduction of the dual-engine `games.db` and `graph.db` files, users and companion tools need a predictable, concise, and consistent dot-directory location across macOS and Windows.

## Decision
Standardize `DataDirForOS(goos, getenv)` in `internal/infrastructure/config/paths.go` to resolve:
- **macOS (`darwin`) / Unix**: `~/.hscli`
- **Windows (`windows`)**: `%USERPROFILE%\.hscli`

Expose `DefaultGamesDBPath()` (`<data_dir>/games.db`) and `DefaultGraphDBPath()` (`<data_dir>/graph.db`) from `internal/infrastructure/config`.

## Consequences
- **Positive**: Predictable, ergonomic location for local SQLite and LadyBugDB files across macOS and Windows; easy to inspect, back up, or reset.
- **Negative**: Existing pre-release data stored under the legacy `.hs-coach-cli` directory is not automatically migrated and must be re-synced if present.
