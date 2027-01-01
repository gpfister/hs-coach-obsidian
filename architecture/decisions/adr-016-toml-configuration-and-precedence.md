---
title: "ADR-016: TOML Configuration File, Precedence & hscli config"
status: Accepted
date: 2027-01-01
tags:
  - adr
  - configuration
  - toml
  - cli
  - hs-coach-cli
---

# ADR-016: TOML Configuration File, Precedence & `hscli config`

## Status
**Accepted**

## Context
`hscli` previously accepted runtime overrides only via CLI flags (`--hearthstone-log-path`, `--openai-api-url`, `--embedding-model`) or fell back to compiled-in defaults. Users with custom Hearthstone log directories or non-default LM Studio endpoints/models had to repeat flags on every command invocation.

Three design questions required formalization:
1. **Format & Parser**: Which configuration format and Go library should be used without violating Clean Architecture?
2. **File Location & Precedence**: Where should the configuration file live across macOS/Linux and Windows, and how should it interact with CLI flags and built-in defaults?
3. **Discoverability**: How should users generate or inspect a valid starter configuration file?

## Decision
1. **TOML Format with `github.com/BurntSushi/toml` in `internal/infrastructure/config`**:
   - Adopt TOML (`config.toml`) parsed via `github.com/BurntSushi/toml` inside `internal/infrastructure/config/toml.go`.
   - `internal/domain` and `internal/usecase` remain completely unaware of TOML or file-based configuration.
2. **Cross-Platform XDG-Style Path (`ConfigPathForOS`)**:
   - Resolve `~/.config/hscli/config.toml` (`$HOME/.config/hscli/config.toml`) on Unix/macOS and `%USERPROFILE%\.config\hscli\config.toml` on Windows (falling back to `os.UserHomeDir()`), keeping user configuration separate from runtime databases in `~/.hscli` ([[architecture/decisions/adr-008-hscli-data-directory-paths|ADR-008]]).
   - Support an explicit `--config <path>` persistent root flag.
3. **Strict Precedence & Fail-Fast Semantics (`PersistentPreRunE`)**:
   - Resolve values in strict order: **CLI explicit flag (`cmd.Flags().Changed(...)`) > non-empty TOML value > built-in default**.
   - Trim whitespace on TOML string values so `""` and whitespace-only entries behave as unset.
   - Ignore `os.ErrNotExist` for the default config path, but fail fast on missing explicit `--config` paths or malformed TOML in any loaded file.
4. **Offline `hscli config` Template Command**:
   - Provide `hscli config` to print a commented-out default `config.toml` template to `stdout`.
   - Bypass `PersistentPreRunE` config loading and startup `/models`/DB checks for `hscli config` so users can always generate a clean template even if their existing `config.toml` is malformed or LM Studio is offline.

## Consequences
- **Positive**:
  - Users can persist local overrides cleanly in a human-readable, commented TOML file while retaining per-invocation CLI flag overrides.
  - Strict separation between `internal/infrastructure/config` (I/O + TOML decoding) and `internal/adapter/cli` (flag precedence) preserves [[architecture/decisions/adr-001-clean-architecture|ADR-001]].
  - `hscli config` provides immediate self-documenting configuration bootstrapping offline.
- **Negative**:
  - Introduces one lightweight external dependency (`github.com/BurntSushi/toml`).
  - Configuration changes require restarting long-running `hscli monitor` sessions (no hot-reload).

## Related
- [[features/toml-config|Feature: TOML Configuration Support, hscli config & make all (toml-config)]]
- [[architecture/decisions/adr-001-clean-architecture|ADR-001: Clean Architecture Layering]]
- [[architecture/decisions/adr-008-hscli-data-directory-paths|ADR-008: Standardized ~/.hscli and %USERPROFILE%\.hscli Data Directory]]
- [[architecture/decisions/adr-012-lmstudio-openai-api-url-and-startup-check|ADR-012: LM Studio Default Model, --openai-api-url Flag & Startup Model Check]]
- [[architecture/decisions/adr-013-configurable-embedding-model-option|ADR-013: Configurable Embedding Model & text-embedding-embeddinggemma-2 Default]]
