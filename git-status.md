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
| **`hs-coach-cli`** | [`hs-coach-cli/`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli) | `main` | `origin/main` (synced) | `456c3df` | Clean |
| **`hs-coach-obsidian`** | [`hs-coach-obsidian/`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-obsidian) | `main` | `origin/main` (synced) | `34869ae` | Clean (PR pending for `docs/768-vectors-purge-data`) |

> [!NOTE]
> Workspace root [`AGENTS.md`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/AGENTS.md) is maintained directly at `/Users/gpfister/Development/Projects/gpfister/hs-ai/AGENTS.md` (non-git root).

---

## Recent Merges & Changelogs

### `hs-coach-cli` — PR #9 (`768-vectors-purge-data`)
- **PR**: `https://github.com/gpfister/hs-coach-cli/pull/9` (`feature/768-vectors-purge-data` → `main`)
- **Merge Commit**: `456c3df` (`Merge pull request #9 from gpfister/feature/768-vectors-purge-data`)
- **Cleanup**: `.worktrees/768-vectors-purge-data` removed & pruned; `feature/768-vectors-purge-data` deleted locally and remotely.
- **Summary**: Updated `domain.EmbeddingDimensions` from `384` to `768`, `domain.ErrInvalidEmbeddingDimension`, and LadyBugDB `Card.card_embedding` / `State.state_embedding` schemas to `FLOAT[768]` (without automatic `384 -> 768` migration); added `PurgeDataUseCase` and `hscli purge-data` (`--yes`/`-y`, `--force`, interactive `[y/N]` prompt, offline startup-check & DB-handle bypass via `isPurgeDataInvocation` in `cmd/hscli/main.go`) to idempotently delete `~/.hscli/games.db` (+ `-wal`, `-shm`) and `~/.hscli/graph.db/`; verified via `make all` (`lint`, `test`, `build`, `sign`) and uncached `go test -race -count=1 ./...`.
- **Recent Commits (`hs-coach-cli` `main`)**:
  - `456c3df` Merge pull request #9 from gpfister/feature/768-vectors-purge-data
  - `36de523` feat: switch to 768-dim embeddings and add hscli purge-data command
  - `b5d8171` Merge pull request #8 from gpfister/bugfix/fix-lmstudio-embedding-error-and-binary

### `hs-coach-cli` — PR #8 (`fix-lmstudio-embedding-error-and-binary`)
- **PR**: `https://github.com/gpfister/hs-coach-cli/pull/8` (`bugfix/fix-lmstudio-embedding-error-and-binary` → `main`)
- **Merge Commit**: `b5d8171` (`Merge pull request #8 from gpfister/bugfix/fix-lmstudio-embedding-error-and-binary`)
- **Cleanup**: `.worktrees/fix-lmstudio-embedding-error-and-binary` removed & pruned; `bugfix/fix-lmstudio-embedding-error-and-binary` deleted locally and remotely; `bin/hscli` rebuilt and signed on `main` (`hscli version b5d8171`).
- **Summary**: Updated `lmstudio.DefaultModel` to `"text-embedding-embeddinggemma-300m"`, added bounded `extractErrorDetail(r io.Reader)` (`maxErrorBodyBytes = 512`) in `lmstudio.Client` to surface LM Studio string (`{"error": "..."}`), OpenAI object (`{"error": {"message": "..."}}`), and raw text HTTP error details on non-200 responses while preserving `domain.ErrEmbeddingUnavailable`, added unit tests for error-body extraction and the updated default model, and rebuilt/signed `bin/hscli`.
- **Recent Commits (`hs-coach-cli` `main`)**:
  - `b5d8171` Merge pull request #8 from gpfister/bugfix/fix-lmstudio-embedding-error-and-binary
  - `d61526d` fix(lmstudio): update default embedding model and surface HTTP error details
  - `5609948` Merge pull request #7 from gpfister/feature/toml-config

### `hs-coach-cli` — PR #7 (`toml-config`)
- **PR**: `https://github.com/gpfister/hs-coach-cli/pull/7` (`feature/toml-config` → `main`)
- **Merge Commit**: `5609948` (`Merge pull request #7 from gpfister/feature/toml-config`)
- **Cleanup**: `.worktrees/toml-config` removed & pruned; `feature/toml-config` deleted locally and remotely.
- **Summary**: Added cross-platform TOML configuration support (`~/.config/hscli/config.toml` on Unix/macOS, `%USERPROFILE%\.config\hscli\config.toml` on Windows) using `github.com/BurntSushi/toml v1.6.0`, `--config` persistent flag, deterministic precedence (`CLI explicit flag > TOML config file > built-in default`), `hscli config` subcommand printing a commented default template to `stdout` without running startup checks, and sequential `make all` target (`lint` → `test` → `build` → `sign`).
- **Recent Commits (`hs-coach-cli` `main`)**:
  - `5609948` Merge pull request #7 from gpfister/feature/toml-config
  - `4155b4f` feat(config): add TOML config support, hscli config subcommand, and make all target
  - `cc3b83d` Merge pull request #6 from gpfister/feature/hscli-reliability-signing

### `hs-coach-cli` — PR #6 (`hscli-reliability-signing`)
- **PR**: `https://github.com/gpfister/hs-coach-cli/pull/6` (`feature/hscli-reliability-signing` → `main`)
- **Merge Commit**: `cc3b83d` (`Merge pull request #6 from gpfister/feature/hscli-reliability-signing`)
- **Cleanup**: `.worktrees/hscli-reliability-signing` removed & pruned; `feature/hscli-reliability-signing` deleted locally and remotely.
- **Summary**: Eliminated past-game replay and duplicate recording on `hscli monitor` via `O(1)` seek-to-EOF initial attach and deterministic game ID derivation with idempotent SQLite persistence; added `--hearthstone-log-path` (keeping `--log-dir` as a hidden, deprecated alias); set `Makefile` `.DEFAULT_GOAL := info`; added `make generate-keys` / `make sign` for macOS (`codesign`) and Windows (Authenticode `.pfx` / `Set-AuthenticodeSignature`); enforced `domain.SignatureVerifier` (`OSSignatureVerifier`) in `SelfUpdateUseCase.Update` before `ReplaceBinary`; and verified strict offline unit test isolation.
- **Recent Commits (`hs-coach-cli` `main`)**:
  - `cc3b83d` Merge pull request #6 from gpfister/feature/hscli-reliability-signing
  - `027b7d9` feat(cli): add monitor deduplication, log path flag, code signing, and signature verification
  - `afcce95` Merge pull request #5 from gpfister/feature/embedding-model-option

### `hs-coach-cli` — PR #5 (`embedding-model-option`)
- **PR**: `https://github.com/gpfister/hs-coach-cli/pull/5` (`feature/embedding-model-option` → `main`)
- **Merge Commit**: `afcce95` (`Merge pull request #5 from gpfister/feature/embedding-model-option`)
- **Cleanup**: `.worktrees/embedding-model-option` removed & pruned; `feature/embedding-model-option` deleted locally and remotely.
- **Summary**: Updated `lmstudio.DefaultModel` to `"text-embedding-embeddinggemma-2"`, added thread-safe `SetModel`/`Model` with `normalizeModel` on `lmstudio.Client` (and synchronized reads via `c.Model()` in `Embed` and `CheckModelAvailability`), registered persistent CLI flag `--embedding-model` on `rootCmd` wired in `PersistentPreRun`, and updated `runEmbeddingModelCheck` stderr warnings to report `deps.EmbedClient.Model()` with `--embedding-model` / `--openai-api-url` hints.
- **Recent Commits (`hs-coach-cli` `main`)**:
  - `afcce95` Merge pull request #5 from gpfister/feature/embedding-model-option
  - `b2c5acc` feat(cli): add --embedding-model flag and update default to text-embedding-embeddinggemma-2
  - `c503a35` Merge pull request #4 from gpfister/feature/lmstudio-model-check

### `hs-coach-cli` — PR #4 (`lmstudio-model-check`)
- **PR**: `https://github.com/gpfister/hs-coach-cli/pull/4` (`feature/lmstudio-model-check` → `main`)
- **Merge Commit**: `c503a35` (`Merge pull request #4 from gpfister/feature/lmstudio-model-check`)
- **Cleanup**: `.worktrees/lmstudio-model-check` removed & pruned; `feature/lmstudio-model-check` deleted locally and remotely.
- **Summary**: Fixed `lmstudio.DefaultModel` to `"embeddinggemma-2"`, added global `--openai-api-url` CLI flag (default `http://localhost:1234/v1`) propagated via `PersistentPreRun` to `lmstudio.Client.SetBaseURL`, and added non-blocking 2s startup `/models` availability verification for `hscli monitor` and `hscli update cards` while keeping `version`, `self-update`, and `--help` offline-friendly.
- **Recent Commits (`hs-coach-cli` `main`)**:
  - `c503a35` Merge pull request #4 from gpfister/feature/lmstudio-model-check
  - `ec7957b` feat(lmstudio): fix default model, add --openai-api-url flag and startup model check
  - `1e8f491` Merge pull request #3 from gpfister/feature/local-dual-engine-game-storage

### `hs-coach-cli` — PR #3 (`local-dual-engine-game-storage`)
- **PR**: `https://github.com/gpfister/hs-coach-cli/pull/3` (`feature/local-dual-engine-game-storage` → `main`)
- **Merge Commit**: `1e8f491` (`Merge pull request #3 from gpfister/feature/local-dual-engine-game-storage`)
- **Cleanup**: `.worktrees/local-dual-engine-game-storage` removed & pruned; `feature/local-dual-engine-game-storage` deleted locally and remotely.
- **Summary**: Implemented dual-engine local storage with pure-Go SQLite (`games.db`, `modernc.org/sqlite`, WAL mode) as system of record and embedded LadyBugDB (`graph.db`) for graph/384-dim cosine vector similarity, LM Studio embeddings (`http://localhost:1234/v1`, `mlx-community/embeddinggemma-2-bf16`) with automatic deferred backfill, `~/.hscli` / `%USERPROFILE%\.hscli` paths, `ClassifyOTK`, all-format recording on `hscli monitor --local-db`, and `CompatibleHearthstonePatch = "31.4"` compatibility warning.
- **Recent Commits (`hs-coach-cli` `main`)**:
  - `1e8f491` Merge pull request #3 from gpfister/feature/local-dual-engine-game-storage
  - `afd9b4a` feat: implement local dual-engine game storage (SQLite + LadyBugDB)
  - `9fd4f9e` Merge pull request #2 from gpfister/bugfix/hearthstone-session-powerlog-parser

### `hs-coach-cli` — PR #2 (`hearthstone-session-powerlog-parser`)
- **PR**: `https://github.com/gpfister/hs-coach-cli/pull/2` (`bugfix/hearthstone-session-powerlog-parser` → `main`)
- **Merge Commit**: `9fd4f9e` (`Merge pull request #2 from gpfister/bugfix/hearthstone-session-powerlog-parser`)
- **Cleanup**: `.worktrees/hearthstone-session-powerlog-parser` removed & pruned; `bugfix/hearthstone-session-powerlog-parser` deleted locally and remotely.
- **Summary**: Added dynamic `Hearthstone_*` session directory discovery, live restart switching, `PowerTaskList` deduplication, stateful `GameState.DebugPrintPower()` / `DebugPrintGame()` parsing, and backwards-compatible synthetic log support.

### `hs-coach-cli` — PR #1 (`scaffold-hs-coach-cli`)
- **PR**: `https://github.com/gpfister/hs-coach-cli/pull/1` (`feature/scaffold-hs-coach-cli` → `main`)
- **Merge Commit**: `7a5dc55` (`Merge pull request #1 from gpfister/feature/scaffold-hs-coach-cli`)
- **Cleanup**: `.worktrees/scaffold-hs-coach-cli` removed & pruned; `feature/scaffold-hs-coach-cli` deleted locally and remotely.

---

## Related Notes
- [[projects/hs-ai|HS AI Workspace (`hs-ai`)]]
- [[projects/hs-coach-cli|hs-coach-cli (`hscli`)]]
- [[features/scaffold-hs-coach-cli|Feature: Scaffold HS AI & hs-coach-cli]]
- [[features/hearthstone-session-powerlog-parser|Feature: Dynamic Hearthstone Session Discovery & Real Power.log Parsing]]
- [[features/local-dual-engine-game-storage|Feature: Local Dual-Engine Game Storage]]
- [[features/lmstudio-model-check|Feature: LM Studio Default Model Fix, --openai-api-url Flag & Startup Model Check]]
- [[features/embedding-model-option|Feature: Configurable Embedding Model (`embedding-model-option`)]]
- [[features/hscli-reliability-signing|Feature: Monitor Deduplication, Log Path Flag, Code Signing, Signature Verification & Test Isolation (`hscli-reliability-signing`)]]
- [[features/toml-config|Feature: TOML Configuration Support, hscli config & make all (`toml-config`)]]
- [[features/fix-lmstudio-embedding-error-and-binary|Bugfix: Fix LM Studio Embedding Model, Surface HTTP Error Bodies & Rebuild bin/hscli (`fix-lmstudio-embedding-error-and-binary`)]]
- [[features/768-vectors-purge-data|Feature: 768-Dimensional Vector Embeddings & hscli purge-data (`768-vectors-purge-data`)]]
