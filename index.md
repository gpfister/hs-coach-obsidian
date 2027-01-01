---
title: HS AI Knowledge Vault
tags:
  - index
  - moc
  - hs-ai
---

# HS AI (`hs-ai`) Knowledge Vault

Centralized technical documentation, architecture decision records (ADRs), feature specifications, issue investigations, and workspace status for **HS AI (`hs-ai`)** and **`hs-coach-cli` (`hscli`)**.

> [!NOTE]
> This vault is maintained autonomously by `@coding-document` under **FSL-1.1-MIT** (Copyright © 2027 Greg PFISTER).

---

## Projects & Status
- [[projects/hs-ai|HS AI Workspace (`hs-ai`)]] — Multi-repository topology, conventions, and MVP scope.
- [[projects/hs-coach-cli|hs-coach-cli (`hscli`)]] — Go 1.27.5 Hearthstone all-format log & deck monitoring CLI with dual-engine SQLite + LadyBugDB storage.
- [[git-status|Workspace Git Status & Branch Topology]] — Repository branches, PR merges, and commit tracking.

## Features & Specifications
- [[features/scaffold-hs-coach-cli|Scaffold HS AI & hs-coach-cli (`scaffold-hs-coach-cli`)]] — Merged (`hs-coach-cli` PR #1, commit `7a5dc55`).
- [[features/hearthstone-session-powerlog-parser|Dynamic Hearthstone Session Discovery & Real Power.log Parsing (`hearthstone-session-powerlog-parser`)]] — Merged (`hs-coach-cli` PR #2, commit `9fd4f9e`).
- [[features/local-dual-engine-game-storage|Local Dual-Engine Game Storage (`local-dual-engine-game-storage`)]] — Merged (`hs-coach-cli` PR #3, commit `1e8f491`).
- [[features/lmstudio-model-check|LM Studio Default Model Fix, --openai-api-url Flag & Startup Model Check (`lmstudio-model-check`)]] — Merged (`hs-coach-cli` PR #4, commit `c503a35`).
- [[features/embedding-model-option|Configurable Embedding Model (`embedding-model-option`)]] — Merged (`hs-coach-cli` PR #5, commit `afcce95`).
- [[features/hscli-reliability-signing|Monitor Deduplication, Log Path Flag, Code Signing, Signature Verification & Test Isolation (`hscli-reliability-signing`)]] — Merged (`hs-coach-cli` PR #6, commit `cc3b83d`).
- [[features/toml-config|TOML Configuration Support, hscli config & make all (`toml-config`)]] — Merged (`hs-coach-cli` PR #7, commit `5609948`).
- [[features/fix-lmstudio-embedding-error-and-binary|Fix LM Studio Embedding Model, Surface HTTP Error Bodies & Rebuild bin/hscli (`fix-lmstudio-embedding-error-and-binary`)]] — Verified / Ready to Merge (`hs-coach-cli` `bugfix/fix-lmstudio-embedding-error-and-binary`, commit `d61526d`).
- [[features/768-vectors-purge-data|768-Dimensional Vector Embeddings & hscli purge-data (`768-vectors-purge-data`)]] — Planned (`hs-coach-cli` `feature/768-vectors-purge-data`).

## Architecture & Decision Records
- [[architecture/overview|System & Clean Architecture Overview]] — Layer boundaries, dependency rules, and runtime flows.
- [[architecture/decisions/adr-001-clean-architecture|ADR-001: Clean Architecture Layering]]
- [[architecture/decisions/adr-002-fsl-1.1-mit-licensing|ADR-002: FSL-1.1-MIT Licensing & Copyright Headers]]
- [[architecture/decisions/adr-003-embedded-ladybugdb|ADR-003: Embedded LadyBugDB Storage]]
- [[architecture/decisions/adr-004-non-fullscreen-bubble-tea|ADR-004: Non-Fullscreen Bubble Tea Terminal UI]]
- [[architecture/decisions/adr-005-sha256-self-update-verification|ADR-005: SHA-256 Self-Update Verification]]
- [[architecture/decisions/adr-006-hearthstone-session-powerlog-parsing|ADR-006: Dynamic Hearthstone Session Discovery & Stateful Power.log Parsing]]
- [[architecture/decisions/adr-007-dual-engine-sqlite-ladybugdb-storage|ADR-007: Dual-Engine SQLite + LadyBugDB Local Storage]]
- [[architecture/decisions/adr-008-hscli-data-directory-paths|ADR-008: Standardized ~/.hscli and %USERPROFILE%\.hscli Data Directory]]
- [[architecture/decisions/adr-009-lm-studio-embeddings-and-deferred-backfill|ADR-009: LM Studio 384-Dim Vector Embeddings & Deferred Backfill]]
- [[architecture/decisions/adr-010-all-format-game-recording|ADR-010: All-Format Hearthstone Game Recording]]
- [[architecture/decisions/adr-011-hardcoded-patch-compatibility-warning|ADR-011: Hardcoded Patch Compatibility Warning]]
- [[architecture/decisions/adr-012-lmstudio-openai-api-url-and-startup-check|ADR-012: LM Studio Default Model, --openai-api-url Flag & Startup Model Check]]
- [[architecture/decisions/adr-013-configurable-embedding-model-option|ADR-013: Configurable Embedding Model & text-embedding-embeddinggemma-2 Default]]
- [[architecture/decisions/adr-014-seek-to-eof-and-deterministic-game-deduplication|ADR-014: Seek-to-EOF Initial Attach & Deterministic Game Deduplication]]
- [[architecture/decisions/adr-015-os-native-code-signing-and-signature-verification|ADR-015: OS-Native Code Signing & Self-Update Signature Verification]]
- [[architecture/decisions/adr-016-toml-configuration-and-precedence|ADR-016: TOML Configuration File, Precedence & hscli config]]
- [[architecture/decisions/adr-017-lmstudio-default-model-300m-and-error-surfacing|ADR-017: LM Studio text-embedding-embeddinggemma-300m Default & Bounded HTTP Error-Body Surfacing]]
- [[architecture/decisions/adr-018-768-dim-vectors-and-purge-data|ADR-018: 768-Dimensional Vector Embeddings Without Auto-Migration & hscli purge-data]]

## Issue Investigations
- [[investigations/index|Issue Investigations Index]] — Archived root-cause diagnoses and remediation assessments.
- [[investigations/hscli-monitor-game-start|hscli monitor Did Not Detect Game Start]] — Resolved (`hs-coach-cli` PR #2, commit `9fd4f9e`).
- [[investigations/graph-indexing-status-400-and-stale-game-id|Deferred Graph Indexing (status 400) & Non-Deterministic live-<unixnano>-<seq> Game ID]] — Approved Assessment (`fix-lmstudio-embedding-error-and-binary`).
