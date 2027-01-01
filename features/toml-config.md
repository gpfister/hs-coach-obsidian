---
title: "Feature: TOML Configuration Support, hscli config & make all Target"
slug: toml-config
status: merged
date: 2027-01-01
tags:
  - feature
  - specification
  - plan
  - hs-coach-cli
  - configuration
  - toml
  - cli
  - makefile
---

# Feature: TOML Configuration Support, `hscli config` & `make all` (`toml-config`)

- **Status**: **Merged** (`hs-coach-cli` [PR #7](https://github.com/gpfister/hs-coach-cli/pull/7), `feature/toml-config` → `main`, merge commit `5609948`, feature commit `4155b4f`; worktree & branch cleaned up)
- **Target Repository**: `hs-coach-cli`
- **Approved Specification**: [specification.md](file:///Users/gpfister/.gemini/antigravity/brain/faed738d-a856-482a-84ac-5b05eeba685c/specification.md)
- **Approved Plan**: [plan.md](file:///Users/gpfister/.gemini/antigravity/brain/d1a2bbde-43e4-41f4-af99-1f68ce529ee6/plan.md)
- **Code & QA Review**: [review-toml-config.md](file:///Users/gpfister/.gemini/antigravity/brain/4504d153-03ff-40e5-9fab-a5ae36739ea5/review-toml-config.md)
- **Related ADR**: [[architecture/decisions/adr-016-toml-configuration-and-precedence|ADR-016: TOML Configuration File, Precedence & hscli config]]
- **Design Resources**: `N/A — Non-UI task`
- **Local Deployment**: Not Required (standalone Go CLI binary built and signed via `Makefile`)

---

## 1. Summary & Problem Motivation

Previously, `hscli` only accepted runtime configuration via CLI flags (`--hearthstone-log-path`, `--openai-api-url`, `--embedding-model`) or fell back to compiled-in OS defaults (`internal/infrastructure/config/paths.go` and `internal/adapter/lmstudio`). Users with non-standard Hearthstone log directories or custom LM Studio endpoints/models had to pass the same flags on every invocation. Additionally, the `Makefile` lacked an aggregate `all` target to run the full local quality and signing pipeline (`lint` → `test` → `build` → `sign`) in a single command.

This feature introduces:
1. Persistent user configuration via a cross-platform TOML file (`~/.config/hscli/config.toml` on Unix/macOS, `%USERPROFILE%\.config\hscli\config.toml` on Windows) and a `--config` CLI override flag.
2. Deterministic configuration precedence (`CLI explicit flags > TOML config file > Built-in defaults`).
3. A new `hscli config` subcommand that outputs a commented-out default `config.toml` template to `stdout` without triggering startup checks.
4. A sequential `make all` target (`lint` → `test` → `build` → `sign`).

---

## 2. Architecture & Precedence Flow

```mermaid
flowchart TD
    Start["hscli [--config path] <command>"] --> IsConfigCmd{"cmd.Name() == 'config'?"}
    IsConfigCmd -- Yes --> PrintTemplate["Write DefaultConfigTemplate to stdout\n(No config load, no /models or DB checks)"]
    IsConfigCmd -- No --> ResolvePath{"--config Changed?"}
    ResolvePath -- Yes --> LoadExplicit["LoadFileConfig(configPath, explicit=true)\nFail fast if empty, missing, or malformed"]
    ResolvePath -- No --> LoadDefault["LoadFileConfig(DefaultConfigPath(), explicit=false)\nIgnore os.ErrNotExist; fail fast if malformed"]
    LoadExplicit --> Precedence
    LoadDefault --> Precedence
    Precedence["Resolve Values:\n1. CLI Flag (if Changed)\n2. TOML non-empty value\n3. Built-in default"] --> Apply["Apply to EmbedClient & monitor logDir"]
```

---

## 3. Functional & Non-Functional Requirements

### FR-1: Configuration File Discovery & `--config` Flag
- **Default Config Path**:
  - **Unix / macOS**: `$HOME/.config/hscli/config.toml` (falling back to `os.UserHomeDir()` if `$HOME` is unset).
  - **Windows**: `%USERPROFILE%\.config\hscli\config.toml` (falling back to `os.UserHomeDir()` if `%USERPROFILE%` is unset).
- **CLI Override**: Persistent root flag `--config <path>` on `NewRootCmd`.
- **Missing & Malformed File Handling**:
  - Missing default config (`explicit == false`, `os.IsNotExist`): silently ignored; built-in defaults used.
  - Missing or empty explicit `--config` (`explicit == true`): fail fast with descriptive error.
  - Malformed TOML syntax or unparseable types in either default or explicit file: fail fast with wrapped error including the file path.

### FR-2: TOML Schema & Empty Value Semantics
```toml
[hearthstone]
log_path = ""

[ai]
openai_api_url = ""
embedding_model = ""
```
- All string fields are trimmed with `strings.TrimSpace`; empty (`""`) or whitespace-only values are treated as **unset**, allowing built-in defaults (or explicit CLI flags) to take effect.

### FR-3: Configuration Precedence
Strict priority order (highest to lowest):
1. **CLI explicit flags** (`cmd.Flags().Changed(...)`): `--hearthstone-log-path` (or deprecated `--log-dir`), `--openai-api-url`, `--embedding-model`.
2. **TOML config file**: Non-empty `[hearthstone].log_path`, `[ai].openai_api_url`, `[ai].embedding_model`.
3. **Built-in defaults**: `config.DefaultHearthstoneLogDir()`, `lmstudio.DefaultBaseURL`, `lmstudio.DefaultModel`.

### FR-4: `hscli config` Subcommand
- Writes a commented-out default `config.toml` template (`config.DefaultConfigTemplate(...)`) to `cmd.OutOrStdout()`.
- Does **not** execute `runStartupChecks`, `runEmbeddingModelCheck`, or load `config.toml` in `PersistentPreRunE`, so it always succeeds offline even if the default config is missing or malformed.

### FR-5: `Makefile` `all` Target
- Adds `all: lint test build sign ## Run lint, test, build, and sign sequentially` to `.PHONY` and the `Makefile` so `make info` lists it and `make all` stops immediately on first failure.

---

## 4. Verified Implementation Mapping (`4155b4f`)

All 13 changed files (`+650 / -7`) adhere to [[architecture/decisions/adr-001-clean-architecture|Clean Architecture]] and [[architecture/decisions/adr-002-fsl-1.1-mit-licensing|FSL-1.1-MIT]] headers (`// Copyright (c) Greg PFISTER. FSL-1.1-MIT.`):

1. **Dependency ([`go.mod`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/go.mod), [`go.sum`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/go.sum))**: Added `github.com/BurntSushi/toml v1.6.0`.
2. **Infrastructure (`internal/infrastructure/config/`)**:
   - [`paths.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/infrastructure/config/paths.go) & [`paths_test.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/infrastructure/config/paths_test.go): `DefaultConfigPath()`, `ConfigPathForOS(goos, getenv)`.
   - [`toml.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/infrastructure/config/toml.go) & [`toml_test.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/infrastructure/config/toml_test.go): `FileConfig`, `HearthstoneConfig`, `AIConfig`, `LoadFileConfig(path, explicit)`, `DefaultConfigTemplate(...)`.
3. **CLI Adapter (`internal/adapter/cli/`)**:
   - [`root.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/adapter/cli/root.go) & [`root_test.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/adapter/cli/root_test.go): `--config` flag, `PersistentPreRunE`, precedence resolution, `newConfigCmd(deps)` registration.
   - [`monitor.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/adapter/cli/monitor.go) & [`monitor_test.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/adapter/cli/monitor_test.go): `logDir` precedence integration.
   - [`config.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/adapter/cli/config.go) & [`config_test.go`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/internal/adapter/cli/config_test.go): `hscli config` subcommand.
4. **Build Automation ([`Makefile`](file:///Users/gpfister/Development/Projects/gpfister/hs-ai/hs-coach-cli/Makefile))**: Added `all` target.

---

## 5. Edge Cases & Verification Results

| Edge Case | Mitigation |
| :--- | :--- |
| Default `~/.config/hscli/config.toml` missing | Ignore `os.ErrNotExist` silently; fall back to built-in defaults. |
| Explicit `--config /missing/path.toml` missing | Fail fast with wrapped file-read error. |
| `--config ""` (explicit empty path) | `cmd.Flags().Changed("config")` is true; fail fast instead of falling back. |
| Malformed TOML or wrong field type | Fail fast with wrapped TOML decode error naming `path`. |
| Whitespace-only TOML values (`"   "`) | Trimmed via `strings.TrimSpace`; treated as unset. |
| `hscli config` with malformed default config or offline LM Studio | Skips config loading in `PersistentPreRunE` and skips startup checks. |

**Verified Results** (`hs-coach-cli`, commit `4155b4f`, merged in `5609948`):
- `go test -v -race ./...`: **PASS** across all packages.
- `golangci-lint run`: **PASS** (`0 issues.`).
- `make info && make lint && make test && make build`: **PASS** (`all` target listed in `make info`, binary built to `bin/hscli`).
