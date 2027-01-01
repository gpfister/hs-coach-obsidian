---
title: hs-coach-cli (hscli)
tags:
  - project
  - go
  - cli
  - hs-coach-cli
---

# `hs-coach-cli` (`hscli`)

- **Repository**: `github.com/gpfister/hs-coach-cli` (public, default branch `main`)
- **Local Path**: [`hs-coach-cli/`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli)
- **Go Module**: `github.com/gpfister/hs-coach-cli` (`go 1.27.5`)
- **Embedded Storage**: `github.com/LadybugDB/go-ladybug v0.17.0`
- **License**: **FSL-1.1-MIT** (Copyright © 2027 Greg PFISTER)

---

## Overview

`hscli` is a local-first Go CLI application for Hearthstone players and power users on **macOS** and **Windows**. It monitors Hearthstone logs and deck state in real time, filters strictly for the **current Standard** format and **latest Hearthstone pack**, persists structured game replays in an embedded **LadyBugDB** database, synchronizes card metadata from `api.hearthstonejson.com`, and renders live events in a non-fullscreen **Charmbracelet Bubble Tea** terminal UI.

---

## CLI Commands (`Cobra` + `Bubble Tea`)

| Command | Flags | Behavior |
| :--- | :--- | :--- |
| `hscli help` | — | Standard Cobra help output listing commands, flags, and usage. |
| `hscli version` | — | Prints semantic version (`-ldflags`), Git commit SHA (`-ldflags`), runtime binary SHA-256 (`os.Executable()`), and `Copyright (c) Greg PFISTER. FSL-1.1-MIT.`. |
| `hscli monitor` | `--local-db`, `--verbose` | Watches Hearthstone logs & deck state in real time; filters Standard format & latest pack; persists replays to embedded LadyBugDB when `--local-db` is set; renders live events in non-fullscreen Bubble Tea (`Ctrl+C` / `q` to exit). |
| `hscli update cards` | — | Synchronizes card metadata from `api.hearthstonejson.com` into local LadyBugDB; paired with automatic startup freshness check. |
| `hscli self-update` | — | Queries GitHub Releases (`github.com/gpfister/hs-coach-cli`), verifies SHA-256 checksum against `checksums.txt`, and safely replaces the binary (including `.old` backup rename on Windows). |

---

## Verified Package Layout

- `cmd/hscli/main.go`: Composition root wiring infrastructure, adapters, use cases, and Cobra CLI execution.
- `internal/domain/`: `errors.go`, `game.go`, `ports.go`, `release.go`.
- `internal/usecase/`: `version.go`, `monitor.go`, `update_cards.go`, `self_update.go` (plus unit tests `*_test.go`).
- `internal/adapter/`:
  - `cli/`: `root.go`, `version.go`, `monitor.go`, `update.go`, `self_update.go`, and `tui/` (`monitor_model.go`, `styles.go`).
  - `storage/ladybug/`: `repository.go`, `driver_cgo.go`, `driver_embedded.go`, `repository_test.go`.
  - `hearthstonejson/`: `client.go`, `client_test.go`.
  - `github/`: `release_client.go`, `self_updater.go`, `release_client_test.go`.
  - `logwatcher/`: `parser.go`, `watcher.go`, `watcher_test.go`.
- `internal/infrastructure/`: `buildinfo/info.go`, `config/paths.go`.

---

## Tooling, Linting & CI/CD

- **`Makefile`**: `build`, `test`, `lint`, `clean` (injecting `Version` and `Commit` via `-ldflags`).
- **`.golangci.yml`**: `golangci-lint` v2 (`version: "2"`) with `errcheck`, `govet`, `ineffassign`, `staticcheck`, `unused`, `revive`, and `gocritic`.
- **`.github/workflows/ci.yml`**: Runs `golangci-lint`, `go test ./...`, and `go build` on `macos-latest` and `windows-latest` on push/PR to `main`.
- **`.github/workflows/release.yml`**: Triggered on `v*` tags; builds `darwin/arm64`, `darwin/amd64`, and `windows/amd64`; includes macOS code signing & notarization placeholders (`APPLE_CERTIFICATE_BASE64`, `APPLE_CERTIFICATE_PASSWORD`, `APPLE_ID`, `APPLE_TEAM_ID`, `APPLE_APP_SPECIFIC_PASSWORD`); generates SHA-256 `checksums.txt` and publishes GitHub Release assets.

---

## Related Notes
- [[projects/hs-ai|HS AI Workspace (`hs-ai`)]]
- [[architecture/overview|System & Clean Architecture Overview]]
- [[features/scaffold-hs-coach-cli|Feature: Scaffold HS AI & hs-coach-cli]]
- [[features/hearthstone-session-powerlog-parser|Feature: Dynamic Hearthstone Session Discovery & Real Power.log Parsing]]
