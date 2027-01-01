---
title: Workspace Git Status & Branch Topology
date: 2027-01-01
tags:
  - git-status
  - status
  - hs-ai
---

# Workspace Git Status & Branch Topology

Real-time repository status, branch tracking, active worktrees, and merge history across `/Users/gpfister/Development/Projects/gpfister/hs-ai`.

---

## Repository Summary

| Repository | Local Path | Active Branch | Tracking | HEAD Commit | Working Tree |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`hs-coach-cli`** | [`hs-coach-cli/`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli) | `main` | `origin/main` (synced) | `9fd4f9e` | Clean |
| **`hs-coach-obsidian`** | [`hs-coach-obsidian/`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-obsidian) | `main` | `origin/main` (synced) | `6b54d67` | Clean (PR pending for `docs/hearthstone-session-powerlog-parser`) |

> [!NOTE]
> Workspace root [`AGENTS.md`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/AGENTS.md) is maintained directly at `/Users/gpfister/Development/Projects/gpfister/hs-ai/AGENTS.md` (non-git root).

---

## Recent Merges & Changelogs

### `hs-coach-cli` — PR #2 (`hearthstone-session-powerlog-parser`)
- **PR**: `https://github.com/gpfister/hs-coach-cli/pull/2` (`bugfix/hearthstone-session-powerlog-parser` → `main`)
- **Merge Commit**: `9fd4f9e` (`Merge pull request #2 from gpfister/bugfix/hearthstone-session-powerlog-parser`)
- **Cleanup**: `.worktrees/hearthstone-session-powerlog-parser` removed & pruned; `bugfix/hearthstone-session-powerlog-parser` deleted locally and remotely.
- **Summary**: Added dynamic `Hearthstone_*` session directory discovery, live restart switching, `PowerTaskList` deduplication, stateful `GameState.DebugPrintPower()` / `DebugPrintGame()` parsing, and backwards-compatible synthetic log support.
- **Recent Commits (`hs-coach-cli` `main`)**:
  - `9fd4f9e` Merge pull request #2 from gpfister/bugfix/hearthstone-session-powerlog-parser
  - `c2d3fd5` fix(logwatcher): add dynamic Hearthstone_* session discovery and real Power.log parser
  - `7a5dc55` Merge pull request #1 from gpfister/feature/scaffold-hs-coach-cli

### `hs-coach-cli` — PR #1 (`scaffold-hs-coach-cli`)
- **PR**: `https://github.com/gpfister/hs-coach-cli/pull/1` (`feature/scaffold-hs-coach-cli` → `main`)
- **Merge Commit**: `7a5dc55` (`Merge pull request #1 from gpfister/feature/scaffold-hs-coach-cli`)
- **Cleanup**: `.worktrees/scaffold-hs-coach-cli` removed & pruned; `feature/scaffold-hs-coach-cli` deleted locally and remotely.
- **Recent Commits (`hs-coach-cli` `main`)**:
  - `7a5dc55` Merge pull request #1 from gpfister/feature/scaffold-hs-coach-cli
  - `7b10604` feat: scaffold hs-coach-cli with Clean Architecture, LadyBugDB, and hscli commands
  - `bea0808` chore: initialize hs-coach-cli repository

---

## Related Notes
- [[projects/hs-ai|HS AI Workspace (`hs-ai`)]]
- [[projects/hs-coach-cli|hs-coach-cli (`hscli`)]]
- [[features/scaffold-hs-coach-cli|Feature: Scaffold HS AI & hs-coach-cli]]
- [[features/hearthstone-session-powerlog-parser|Feature: Dynamic Hearthstone Session Discovery & Real Power.log Parsing]]
