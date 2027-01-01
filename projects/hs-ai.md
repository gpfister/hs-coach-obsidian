---
title: HS AI Workspace (hs-ai)
tags:
  - project
  - workspace
  - hs-ai
---

# HS AI (`hs-ai`)

**HS AI (`hs-ai`)** is a general-purpose coaching and assistant suite. For the Minimum Viable Product (MVP), it delivers `hscli` (`hs-coach-cli`), a local-first CLI tool for **macOS** and **Windows** that monitors Hearthstone logs and deck state in real time, focuses strictly on the **current Standard** format and **latest Hearthstone pack**, builds structured game replays in embedded **LadyBugDB**, synchronizes card metadata from `api.hearthstonejson.com`, and renders live events in a non-fullscreen **Bubble Tea** terminal UI.

---

## Multi-Repository Topology

Workspace root: [`hs-ai/`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai) (orchestration directory, not a single monorepo).

```mermaid
flowchart TD
    Root["hs-ai/ (Workspace Root)"]
    Agents["AGENTS.md (Global Conventions)"]
    CLI["hs-coach-cli/ (github.com/gpfister/hs-coach-cli, branch: main)"]
    Obsidian["hs-coach-obsidian/ (github.com/gpfister/hs-coach-obsidian, branch: main)"]

    Root --> Agents
    Root --> CLI
    Root --> Obsidian
```

| Repository / Path | Role | Default Branch |
| :--- | :--- | :--- |
| [`AGENTS.md`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/AGENTS.md) | Global multi-repo agent instructions, Clean Architecture rules, FSL-1.1-MIT headers, and Obsidian expectations | N/A (workspace root) |
| [`hs-coach-cli/`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli) | Go `1.27.5` CLI application (`hscli`), tests, `Makefile`, `golangci-lint`, GitHub Actions CI/CD | `main` |
| [`hs-coach-obsidian/`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-obsidian) | Obsidian knowledge vault for project docs, ADRs, feature specs, git status, and session archival | `main` |

---

## Global Standards & Conventions

- **Architecture**: Clean Architecture (`go-clean-architecture`) with strict inward-only dependencies (`domain` ← `usecase` ← `adapter` ← `infrastructure` ← `cmd/`). See [[architecture/decisions/adr-001-clean-architecture|ADR-001]].
- **Licensing**: **FSL-1.1-MIT** (Functional Source License, Version 1.1, MIT Future License with two-year conversion to MIT), copyright holder **Greg PFISTER**, year **2027**. Mandatory header on source files and manifests: `Copyright (c) Greg PFISTER. FSL-1.1-MIT.`. See [[architecture/decisions/adr-002-fsl-1.1-mit-licensing|ADR-002]].
- **Target Platforms**: macOS (`darwin/arm64`, `darwin/amd64`) and Windows (`windows/amd64`).

---

## Related Notes
- [[projects/hs-coach-cli|hs-coach-cli (`hscli`)]]
- [[features/scaffold-hs-coach-cli|Feature: Scaffold HS AI & hs-coach-cli]]
- [[architecture/overview|System & Clean Architecture Overview]]
