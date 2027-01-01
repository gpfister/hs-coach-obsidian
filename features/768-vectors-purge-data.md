---
title: "Feature: 768-Dimensional Vector Embeddings & hscli purge-data"
slug: 768-vectors-purge-data
status: merged
date: 2027-01-01
tags:
  - feature
  - specification
  - plan
  - hs-coach-cli
  - embeddings
  - ladybugdb
  - cli
---

# Feature: 768-Dimensional Vector Embeddings & `hscli purge-data` (`768-vectors-purge-data`)

- **Status**: **Merged** (`hs-coach-cli` PR #9, merge commit `456c3df`, `feature/768-vectors-purge-data` and worktree `.worktrees/768-vectors-purge-data` removed and pruned)
- **PR**: [PR #9](https://github.com/gpfister/hs-coach-cli/pull/9) (`feature/768-vectors-purge-data` → `main`)
- **Target Repository**: `hs-coach-cli`
- **Approved Specification**: [specification.md](file:///Users/gpfister/.gemini/antigravity/brain/1b0e445b-1011-48a9-98b6-963f551d83e7/specification.md)
- **Approved Plan**: [plan.md](file:///Users/gpfister/.gemini/antigravity/brain/1b0e445b-1011-48a9-98b6-963f551d83e7/plan.md)
- **Review Report**: [review-768-vectors-purge-data.md](file:///Users/gpfister/.gemini/antigravity/brain/1b0e445b-1011-48a9-98b6-963f551d83e7/review-768-vectors-purge-data.md)
- **Related ADRs**:
  - [[architecture/decisions/adr-018-768-dim-vectors-and-purge-data|ADR-018: 768-Dimensional Vector Embeddings Without Auto-Migration & hscli purge-data]]
  - [[architecture/decisions/adr-009-lm-studio-embeddings-and-deferred-backfill|ADR-009: LM Studio 384-Dim Vector Embeddings & Deferred Backfill]] *(amended)*
  - [[architecture/decisions/adr-017-lmstudio-default-model-300m-and-error-surfacing|ADR-017: LM Studio text-embedding-embeddinggemma-300m Default & Bounded HTTP Error-Body Surfacing]]
- **Design Resources**: `N/A — Non-UI task`
- **Local Deployment**: Not Required (standalone Go CLI binary built and signed via `Makefile`)

---

## 1. Summary & Problem Motivation

`hs-coach-cli` (`hscli`) currently enforces a fixed 384-dimensional vector size (`domain.EmbeddingDimensions = 384`) across domain validation, the LM Studio embedding adapter, and the LadyBugDB (`graph.db`) schema (`FLOAT[384]`). However, the configured default embedding model (`text-embedding-embeddinggemma-300m` via LM Studio) produces **768-dimensional** vectors, causing embedding ingestion and vector indexing to fail dimension validation or schema insertion.

Because existing local `graph.db` instances created with `FLOAT[384]` cannot be altered in-place without schema/data recreation—and automatic `384 -> 768` migration is not desired—users also need a clean, offline-friendly CLI command (`hscli purge-data`) to delete local `games.db` (SQLite) and `graph.db` (LadyBugDB) data before re-indexing.

---

## 2. Architecture & Flows

```mermaid
flowchart TD
    subgraph Vectors["768-Dim Vector Pipeline"]
        LMS["LM Studio\n(text-embedding-embeddinggemma-300m)"] -->|"768-dim []float32"| Val["domain.EmbeddingDimensions == 768\n(internal/domain/game.go)"]
        Val --> LDB["LadyBugDB graph.db\nCard.card_embedding FLOAT[768]\nState.state_embedding FLOAT[768]"]
    end

    subgraph Purge["hscli purge-data Lifecycle"]
        CLI["cmd/hscli/main.go\nisPurgeDataInvocation(args)"] -->|"true: skip sqlite.Open & ladybug.Open"| Cmd["internal/adapter/cli/purge_data.go\n(skip startup & embedding checks)"]
        Cmd -->|"--yes / -y / --force OR y/yes"| UC["internal/usecase/purge_data.go\nPurgeDataUseCase.Execute"]
        Cmd -->|"n / empty / EOF"| Abort["Print 'Aborted.' & exit 0"]
        UC --> Del["Remove games.db, -wal, -shm\n& RemoveAll graph.db/\n(ignore os.ErrNotExist)"]
    end
```

---

## 3. Functional & Non-Functional Requirements

### FR-1: Fixed 768-Dimensional Vector Embeddings
1. **Domain Constant ([`internal/domain/game.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/domain/game.go))**: Update `domain.EmbeddingDimensions` from `384` to `768` and update its docstring for `text-embedding-embeddinggemma-300m`.
2. **Domain Sentinel Error ([`internal/domain/errors.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/domain/errors.go))**: Update `domain.ErrInvalidEmbeddingDimension` message to `"invalid embedding dimension: expected 768"` and update its docstring.
3. **LadyBugDB Native Schema ([`internal/adapter/storage/ladybug/driver_cgo.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/adapter/storage/ladybug/driver_cgo.go))**: Update `initSchema()` DDL for `Card.card_embedding` and `State.state_embedding` from `FLOAT[384]` to `FLOAT[768]`.
4. **Cross-Layer Consistency & Tests**: Update docstrings, comments, and unit tests across `internal/domain`, `internal/adapter/lmstudio`, `internal/adapter/storage/ladybug`, and `internal/usecase` to expect and validate `768` dimensions.
5. **No Automatic Migration**: Do **not** implement automatic `384 -> 768` schema or vector migration logic in `graph.db`.

### FR-2: `hscli purge-data` CLI Command
1. **Command & Flags (`internal/adapter/cli`)**:
   - Add `purge-data` subcommand to `rootCmd`.
   - Support interactive confirmation (`y/N`, defaulting to abort on empty, non-`y`/`yes`, or `io.EOF`).
   - Support `--yes` / `-y` and `--force` flags to bypass confirmation.
   - Support inherited `--config` flag offline without network access.
2. **Target Files Deleted (Idempotent)**:
   - SQLite database at `config.DefaultGamesDBPath()` (`~/.hscli/games.db` on Unix/macOS, `%USERPROFILE%\.hscli\games.db` on Windows) plus `-wal` and `-shm` sidecars.
   - LadyBugDB directory at `config.DefaultGraphDBPath()` (`~/.hscli/graph.db` on Unix/macOS, `%USERPROFILE%\.hscli\graph.db` on Windows).
   - Missing files/directories (`os.ErrNotExist`) are treated as no-ops.
3. **Offline & Startup Check Bypass**: Skip startup card database checks, GitHub self-update checks, and LM Studio embedding model checks.
4. **Database Handle Lifecycle ([`cmd/hscli/main.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/cmd/hscli/main.go))**: Skip opening `games.db` and `graph.db` when `purge-data` is invoked so no OS file locks block deletion on macOS or Windows.
5. **Clean Architecture & Licensing**: Strict inward-only dependencies (`cmd/hscli` -> `internal/infrastructure` -> `internal/adapter` -> `internal/usecase` -> `internal/domain`) and `// Copyright (c) Greg PFISTER. FSL-1.1-MIT.` headers on all new/modified `.go` files.

### FR-3: Build, Lint, Test & Sign
- Run `make all` (`lint`, `test`, `build`, `sign`) in `hs-coach-cli` to verify all linters, race tests, binary compilation, and OS-native signing for `bin/hscli`.

---

## 4. Work Breakdown (`hs-coach-cli`)

| Step | Layer | Target Files | Summary |
| :--- | :--- | :--- | :--- |
| **1** | Git Worktree | `hs-coach-cli/.worktrees/768-vectors-purge-data` | Create isolated worktree on `feature/768-vectors-purge-data` from `main`. |
| **2** | Domain & Adapters | `internal/domain/game.go`, `errors.go`, `ports.go`, `internal/adapter/storage/ladybug/driver_cgo.go`, `internal/adapter/lmstudio/client.go` | Update `EmbeddingDimensions` to `768`, `ErrInvalidEmbeddingDimension`, `FLOAT[768]` DDL, and docstrings; verify existing tests pass without auto-migration. |
| **3** | Use Case | `internal/usecase/purge_data.go`, `internal/usecase/purge_data_test.go` | Implement `PurgeDataUseCase` (stdlib-only) to remove `games.db`, `-wal`, `-shm`, and `graph.db/` idempotently, plus unit tests. |
| **4** | CLI Adapter | `internal/adapter/cli/purge_data.go`, `root.go`, `purge_data_test.go` | Implement `newPurgeDataCmd`, wire `PurgeDataUC` in `Dependencies`, handle `y/N` / `--yes` / `-y` / `--force`, and test offline/interactive flows. |
| **5** | Composition Root | `cmd/hscli/main.go` | Detect `purge-data` via `isPurgeDataInvocation(args)` and skip opening SQLite/LadyBugDB handles prior to `Execute()`. |

---

## 5. Edge Cases & Mitigations

| Edge Case | Mitigation |
| :--- | :--- |
| **Open DB handles on Windows/macOS** during `purge-data` | Skip `sqlite.Open` and `ladybug.Open` in `cmd/hscli/main.go` when `purge-data` is invoked. |
| **SQLite WAL/SHM sidecar files** | Explicitly remove `<games.db>-wal` and `<games.db>-shm`, ignoring `os.ErrNotExist`. |
| **Non-existent `games.db` or `graph.db`** | Treat `os.ErrNotExist` as a no-op and report cleanly (`No local data found to purge.`). |
| **Existing 384-dim `graph.db` after upgrade** | No automatic migration; users run `hscli purge-data` before re-indexing with 768-dim vectors. |
| **Non-interactive / EOF stdin** without `--yes` | Treat `io.EOF` or empty input as declined (`N`) and abort without deleting. |

---

## 6. Verifiable Acceptance Criteria

1. `domain.EmbeddingDimensions` equals `768`.
2. `domain.ErrInvalidEmbeddingDimension.Error()` equals `"invalid embedding dimension: expected 768"`.
3. `driver_cgo.go` defines `card_embedding FLOAT[768]` and `state_embedding FLOAT[768]`.
4. All unit tests across `internal/domain`, `internal/adapter/lmstudio`, `internal/adapter/storage/ladybug`, and `internal/usecase` pass with 768-dimensional vectors.
5. `hscli purge-data` prompts `y/N` by default; `n`, empty input, or EOF leaves `games.db` and `graph.db` untouched.
6. `hscli purge-data --yes` (and `-y` / `--force`) deletes `games.db`, `games.db-wal`, `games.db-shm`, and `graph.db` offline without LM Studio, GitHub, or HearthstoneJSON connections, exiting `0`.
7. Running `hscli purge-data --yes` when database files do not exist exits `0` without error.
8. `make all` (`lint`, `test`, `build`, `sign`) in `hs-coach-cli` exits `0` and produces signed `bin/hscli`.

---

## 7. Implementation & Verification Summary

- **Commit**: `36de523` on `feature/768-vectors-purge-data` (`11 files changed, 493 insertions(+), 14 deletions(-)`), matching `plan.md` with zero unplanned changes; merged to `main` via [PR #9](https://github.com/gpfister/hs-coach-cli/pull/9) (`456c3df`).
- **Verification**:
  - `make all`: `golangci-lint run` (0 issues), `go test -v -race ./...` (PASS), `go build` (`bin/hscli` PASS), `codesign --force --sign "HSCLI Local Dev Signing" bin/hscli` (PASS).
  - `go test -race -count=1 ./...`: Uncached PASS across all packages (`cli`, `github`, `hearthstonejson`, `lmstudio`, `logwatcher`, `ladybug`, `sqlite`, `config`, `usecase`).
  - `./bin/hscli purge-data --help`: Verified expected usage and `--force`, `-y`/`--yes` flags.
- **Clean Architecture & Licensing**: Verified `internal/domain` has zero `internal/` imports, `internal/usecase` imports only `internal/domain`, and all 11 modified/new `.go` files begin with `// Copyright (c) Greg PFISTER. FSL-1.1-MIT.`.
