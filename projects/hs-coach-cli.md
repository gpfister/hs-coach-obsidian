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
- **Configuration**: Cross-platform TOML (`~/.config/hscli/config.toml` on Unix/macOS, `%USERPROFILE%\.config\hscli\config.toml` on Windows) with `--config` override and `CLI flag > config.toml > built-in default` precedence
- **Local Storage**: Dual-engine **SQLite** (`modernc.org/sqlite`, `~/.hscli/games.db`) + embedded **LadyBugDB** (`github.com/LadybugDB/go-ladybug v0.17.0`, `~/.hscli/graph.db`)
- **Vector Embeddings**: Local **LM Studio** (`http://localhost:1234/v1` default via `--openai-api-url`, `text-embedding-embeddinggemma-300m` default via `--embedding-model`, 768-dim cosine)
- **License**: **FSL-1.1-MIT** (Copyright © 2027 Greg PFISTER)

---

## Overview

`hscli` is a local-first Go CLI application for Hearthstone players and power users on **macOS** and **Windows**. It monitors Hearthstone logs and deck state in real time across **all Hearthstone formats** (`STANDARD`, `WILD`, `CASUAL`, `TWIST`, `ARENA`, etc.), persists canonicalized decks, match telemetry, compressed raw replays, and card metadata into a WAL-mode **SQLite** system of record (`games.db`), indexes graph relationships and 768-dimensional cosine embeddings into embedded **LadyBugDB** (`graph.db`) with automatic deferred backfill when LM Studio is offline, synchronizes card metadata from `api.hearthstonejson.com`, and renders live events in a non-fullscreen **Charmbracelet Bubble Tea** terminal UI.

---

## CLI Commands (`Cobra` + `Bubble Tea`)

Global persistent flags (precedence: `CLI flag > config.toml > built-in default`):
- `--config` (optional explicit path to `config.toml`; defaults to `~/.config/hscli/config.toml` on Unix/macOS or `%USERPROFILE%\.config\hscli\config.toml` on Windows)
- `--openai-api-url` (default `"http://localhost:1234/v1"`)
- `--embedding-model` (default `"text-embedding-embeddinggemma-300m"`)

| Command | Flags | Behavior |
| :--- | :--- | :--- |
| `hscli help` | — | Standard Cobra help output listing commands, flags, and usage (offline-friendly). |
| `hscli version` | — | Prints semantic version (`-ldflags`), Git commit SHA (`-ldflags`), runtime binary SHA-256 (`os.Executable()`), and `Copyright (c) Greg PFISTER. FSL-1.1-MIT.` (offline-friendly). |
| `hscli config` | — | Prints a commented-out default `config.toml` template (`[hearthstone]`, `[ai]`) to `stdout` without loading `config.toml` or running startup `/models` or DB checks (offline-friendly). |
| `hscli purge-data` | `--yes` / `-y`, `--force` | Prompts `[y/N]` by default (aborting on `n`, empty input, or `EOF`) and idempotently deletes `~/.hscli/games.db` (+ `-wal`, `-shm`) and `~/.hscli/graph.db/`; skips opening DB handles and startup card/update/LM Studio checks (offline-friendly). |
| `hscli monitor` | `--hearthstone-log-path`, `--local-db`, `--verbose` (`--log-dir` hidden/deprecated alias) | Verifies LM Studio `/models` availability for the configured `--embedding-model` (default `text-embedding-embeddinggemma-300m`, 2s non-blocking check) and startup patch compatibility; attaches at EOF (`O(1)`) to pre-existing `Power.log` files and reads new session folders from offset `0` across all formats; persists deduplicated replays, decks, turns, and OTK classifications to `games.db` and indexes graph/vector nodes into `graph.db` when `--local-db` is set (with deferred backfill); renders live events in non-fullscreen Bubble Tea (`Ctrl+C` / `q` to exit). |
| `hscli update cards` | — | Verifies LM Studio `/models` availability for the configured `--embedding-model` (default `text-embedding-embeddinggemma-300m`, 2s non-blocking check); synchronizes card metadata from `api.hearthstonejson.com` into `games.db` and indexes 768-dim card embeddings into `graph.db` (non-fatal warning + deferred backfill if LM Studio is offline); paired with startup freshness and patch compatibility (`CompatibleHearthstonePatch`) checks. |
| `hscli self-update` | — | Queries GitHub Releases (`github.com/gpfister/hs-coach-cli`), verifies SHA-256 checksum against `checksums.txt` and OS-native binary signature (`codesign` on macOS, Authenticode on Windows), and safely replaces the binary (including `.old` backup rename on Windows). |

---

## Verified Package Layout

- `cmd/hscli/main.go`: Composition root wiring infrastructure, adapters (`sqlite`, `ladybug`, `lmstudio`, `logwatcher`, `hearthstonejson`, `github`, `cli`), use cases, and Cobra CLI execution (with `isPurgeDataInvocation` DB-handle bypass).
- `internal/domain/`: `errors.go`, `game.go`, `ports.go`, `release.go`.
- `internal/usecase/`: `version.go`, `monitor.go`, `update_cards.go`, `self_update.go`, `purge_data.go`, `otk.go`, `backfill.go` (plus unit tests `*_test.go`).
- `internal/adapter/`:
  - `cli/`: `root.go`, `root_test.go`, `config.go`, `config_test.go`, `version.go`, `monitor.go`, `monitor_test.go`, `update.go`, `self_update.go`, `purge_data.go`, `purge_data_test.go`, and `tui/` (`monitor_model.go`, `styles.go`).
  - `storage/sqlite/`: `repository.go`, `repository_test.go`.
  - `storage/ladybug/`: `repository.go`, `driver_cgo.go`, `driver_embedded.go`, `repository_test.go`.
  - `lmstudio/`: `client.go`, `client_test.go`.
  - `hearthstonejson/`: `client.go`, `client_test.go`.
  - `github/`: `release_client.go`, `self_updater.go`, `signature_verifier.go`, `release_client_test.go`, `signature_verifier_test.go`.
  - `logwatcher/`: `parser.go`, `watcher.go`, `watcher_test.go`.
- `internal/infrastructure/`: `buildinfo/info.go`, `config/paths.go`, `config/paths_test.go`, `config/toml.go`, `config/toml_test.go`.

---

## Tooling, Linting & CI/CD

- **`Makefile`**: `info` (`.DEFAULT_GOAL`), `all` (`lint` → `test` → `build` → `sign`), `build`, `test`, `lint`, `clean`, `generate-keys`, `sign` (injecting `Version` and `Commit` via `-ldflags`, plus local macOS `codesign` and Windows Authenticode signing).
- **`.golangci.yml`**: `golangci-lint` v2 (`version: "2"`) with `errcheck`, `govet`, `ineffassign`, `staticcheck`, `unused`, `revive`, and `gocritic`.
- **`.github/workflows/ci.yml`**: Runs `golangci-lint`, `go test ./...`, and `go build` on `macos-latest` and `windows-latest` on push/PR to `main`.
- **`.github/workflows/release.yml`**: Triggered on `v*` tags; builds `darwin/arm64`, `darwin/amd64`, and `windows/amd64`; includes macOS code signing & notarization placeholders (`APPLE_CERTIFICATE_BASE64`, `APPLE_CERTIFICATE_PASSWORD`, `APPLE_ID`, `APPLE_TEAM_ID`, `APPLE_APP_SPECIFIC_PASSWORD`); generates SHA-256 `checksums.txt` and publishes GitHub Release assets.

---

## Related Notes
- [[projects/hs-ai|HS AI Workspace (`hs-ai`)]]
- [[architecture/overview|System & Clean Architecture Overview]]
- [[features/scaffold-hs-coach-cli|Feature: Scaffold HS AI & hs-coach-cli]]
- [[features/hearthstone-session-powerlog-parser|Feature: Dynamic Hearthstone Session Discovery & Real Power.log Parsing]]
- [[features/local-dual-engine-game-storage|Feature: Local Dual-Engine Game Storage]]
- [[features/lmstudio-model-check|Feature: LM Studio Default Model Fix, --openai-api-url Flag & Startup Model Check]]
- [[features/embedding-model-option|Feature: Configurable Embedding Model (`embedding-model-option`)]]
- [[features/hscli-reliability-signing|Feature: hscli Reliability, Log Path Flag, Code Signing & Test Isolation (`hscli-reliability-signing`)]]
- [[features/toml-config|Feature: TOML Configuration Support, hscli config & make all (`toml-config`)]]
- [[features/fix-lmstudio-embedding-error-and-binary|Bugfix: Fix LM Studio Embedding Model, Surface HTTP Error Bodies & Rebuild bin/hscli (`fix-lmstudio-embedding-error-and-binary`)]]
- [[features/768-vectors-purge-data|Feature: 768-Dimensional Vector Embeddings & hscli purge-data (`768-vectors-purge-data`)]]
