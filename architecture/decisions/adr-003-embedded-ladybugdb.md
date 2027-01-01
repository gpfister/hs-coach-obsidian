---
title: "ADR-003: Embedded LadyBugDB Storage"
status: Accepted
date: 2027-01-01
tags:
  - adr
  - storage
  - ladybugdb
---

# ADR-003: Embedded LadyBugDB Storage

## Status
**Accepted**

## Context
`hscli` is a local-first CLI tool for macOS and Windows that must persist structured game replays (`hscli monitor --local-db`) and synchronized Hearthstone card metadata (`hscli update cards`) without requiring users to install, configure, or run a separate database daemon.

## Decision
Use embedded **LadyBugDB** (in-process) as the local persistence engine, encapsulated behind `ReplayRepository` and `CardRepository` interfaces in `internal/domain/ports.go` and implemented in `internal/adapter/storage/ladybug/`.

## Consequences
- **Positive**: Zero-ops local-first user experience; single binary distribution; clean adapter boundary allows unit testing use cases without native database dependencies.
- **Negative**: Any CGO or native library requirements for LadyBugDB bindings on macOS/Windows runners must be explicitly handled in CI/CD (`ci.yml`, `release.yml`) and documented in `README.md`.
