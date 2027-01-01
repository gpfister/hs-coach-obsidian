---
title: "Feature: Scaffold HS AI & hs-coach-cli"
slug: scaffold-hs-coach-cli
status: planned
tags:
  - feature
  - specification
  - plan
  - hs-coach-cli
---

# Feature: Scaffold HS AI & `hs-coach-cli` (`scaffold-hs-coach-cli`)

- **Approved Grooming**: [Project_Request_Grooming.md](file:///Users/gpfister/.gemini/antigravity-cli/brain/6e2d8ec8-952c-41d6-a68c-496ed40fdc5a/Project_Request_Grooming.md)
- **Approved Specification**: [specification.md](file:///Users/gpfister/.gemini/antigravity-cli/brain/8bd73a96-696f-4eea-858e-56406a17c8b9/specification.md)
- **Approved Plan**: [plan.md](file:///Users/gpfister/.gemini/antigravity-cli/brain/52495890-1f61-4d94-95b6-97ce5f66188a/plan.md)

---

## 1. Functional Requirements Summary

1. **FR-1 — Global Multi-Repo Conventions (`hs-ai/AGENTS.md`)**:
   - Define multi-repo topology (`hs-coach-cli/`, `hs-coach-obsidian/` on `main`), Clean Architecture layer boundaries, FSL-1.1-MIT copyright headers (`Copyright (c) Greg PFISTER. FSL-1.1-MIT.`), and Obsidian documentation expectations.
2. **FR-2 — Git & GitHub Initialization (`hs-coach-cli`)**:
   - Initialize `hs-coach-cli` on `main`, create public GitHub repo `github.com/gpfister/hs-coach-cli`, and implement inside `.worktrees/scaffold-hs-coach-cli` on `feature/scaffold-hs-coach-cli`.
3. **FR-3 — Project Scaffolding & Tooling**:
   - `go.mod` (`github.com/gpfister/hs-coach-cli`, `go 1.27.5`), Clean Architecture packages (`cmd/hscli`, `internal/domain`, `internal/usecase`, `internal/adapter`, `internal/infrastructure`), `LICENSE` (FSL-1.1-MIT), `.gitignore`, `README.md`, `Makefile`, `.golangci.yml`, `.github/workflows/ci.yml`, and `.github/workflows/release.yml`.
4. **FR-4 — `hscli` Cobra + Non-Fullscreen Bubble Tea CLI**:
   - `hscli help`
   - `hscli version` (version, commit SHA, runtime binary SHA-256, copyright notice)
   - `hscli monitor --local-db --verbose` (Standard format + latest pack filtering, LadyBugDB persistence, non-fullscreen Bubble Tea output)
   - `hscli update cards` (`api.hearthstonejson.com` sync + startup freshness check)
   - `hscli self-update` (GitHub Releases check + SHA-256 verification against `checksums.txt`)
5. **FR-5 — Verification & Quality Gates**:
   - `go test ./...`, `golangci-lint run`, `make build`, `make test`, `make lint`, `make clean` all pass cleanly.

---

## 2. Implementation Plan Overview

| Target | Branch / Worktree | Key Deliverables |
| :--- | :--- | :--- |
| **Workspace Root** (`hs-ai/`) | Non-git root | `AGENTS.md` |
| **`hs-coach-cli/`** | `main` bootstrap → `.worktrees/scaffold-hs-coach-cli` (`feature/scaffold-hs-coach-cli`) | `LICENSE`, `.gitignore`, `go.mod`, `Makefile`, `.golangci.yml`, `README.md`, `.github/workflows/{ci,release}.yml`, Clean Architecture packages, unit tests |
| **`hs-coach-obsidian/`** | `.worktrees/scaffold-hs-coach-cli` (`docs/scaffold-hs-coach-cli`) | Project docs, Clean Architecture overview, feature spec/plan, 5 ADRs, git-status tracking |

---

## 3. Key Edge Cases & Mitigations

- **LadyBugDB CGO / Cross-Compile Constraints**: Encapsulate LadyBugDB behind `ReplayRepository` and `CardRepository` domain ports so unit tests use mock/in-memory implementations alongside adapter tests.
- **Missing Hearthstone Logs**: Detect OS-specific log paths (`darwin`/`windows`), support path overrides, and display a non-fatal waiting state in Bubble Tea.
- **Non-Standard / Older Pack Events**: Explicitly filter out Wild, Casual, and non-latest-pack events before persistence and display.
- **Offline Card DB**: Startup freshness check logs a non-blocking warning if local DB exists; `hscli update cards` returns contextual HTTP/timeout errors.
- **Self-Update Integrity & Windows File Locking**: Abort immediately on SHA-256 mismatch or missing checksum before touching the current executable; rename running `.exe` to `.old` backup on Windows before moving verified binary into place.

---

## 4. Related Notes
- [[architecture/overview|System & Clean Architecture Overview]]
- [[architecture/decisions/adr-001-clean-architecture|ADR-001: Clean Architecture]]
- [[architecture/decisions/adr-003-embedded-ladybugdb|ADR-003: Embedded LadyBugDB]]
- [[architecture/decisions/adr-004-non-fullscreen-bubble-tea|ADR-004: Non-Fullscreen Bubble Tea]]
- [[architecture/decisions/adr-005-sha256-self-update-verification|ADR-005: SHA-256 Self-Update Verification]]
