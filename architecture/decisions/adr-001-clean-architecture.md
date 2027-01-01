---
title: "ADR-001: Clean Architecture Layering"
status: Accepted
date: 2027-01-01
tags:
  - adr
  - architecture
  - clean-architecture
---

# ADR-001: Clean Architecture Layering (`go-clean-architecture`)

## Status
**Accepted**

## Context
`hs-coach-cli` (`hscli`) integrates multiple external systems: Cobra CLI routing, Charmbracelet Bubble Tea TUI rendering, embedded LadyBugDB storage, `api.hearthstonejson.com` HTTP syncing, GitHub Releases self-update, and OS-specific Hearthstone log file watching on macOS and Windows. Coupling business logic directly to these frameworks or CGO/OS drivers would make unit testing fragile and cross-platform maintenance difficult.

## Decision
Adopt **Clean Architecture** (`go-clean-architecture`) with strict inward-only dependencies across `internal/domain`, `internal/usecase`, `internal/adapter`, `internal/infrastructure`, and `cmd/hscli`:
- `internal/domain` defines core entities, sentinel errors, and port interfaces with zero external framework imports.
- `internal/usecase` implements application business rules depending solely on `internal/domain`.
- `internal/adapter` implements domain ports for CLI/TUI, LadyBugDB, HearthstoneJSON, GitHub Releases, and log watching.
- `internal/infrastructure` provides configuration, OS path resolution, and `-ldflags` build metadata.
- `cmd/hscli/main.go` serves as the composition root.

## Consequences
- **Positive**: High unit testability using mock/in-memory port implementations; framework or storage swaps remain isolated to `internal/adapter`; cross-platform builds remain clean.
- **Negative**: Slightly more boilerplate (port interfaces and DTO/entity mapping) compared to a flat package layout.
