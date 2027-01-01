---
title: "ADR-011: Hardcoded Patch Compatibility Warning"
status: Accepted
date: 2027-01-01
tags:
  - adr
  - compatibility
  - hearthstone
  - hs-coach-cli
---

# ADR-011: Hardcoded Patch Compatibility Warning

## Status
**Accepted**

## Context
Hearthstone updates frequently, occasionally changing `Power.log` formats, card IDs, or game rules. When a user runs an older `hscli` binary against a newer Hearthstone patch, silent incompatibilities can degrade log parsing or card matching without clear user feedback.

## Decision
Define a hardcoded `CompatibleHearthstonePatch` constant in `internal/infrastructure/config` using Hearthstone release-notes format (`major.minor` or `major.minor.patch`). During startup checks and/or runtime log/metadata inspection, compare the detected Hearthstone patch (from Hearthstone logs or HearthstoneJSON metadata) against `CompatibleHearthstonePatch` and emit a **non-fatal CLI warning** if they differ.

## Consequences
- **Positive**: Users receive immediate, actionable visibility when Hearthstone updates beyond the tested patch without blocking `hscli monitor` or `hscli update`.
- **Negative**: Requires updating `CompatibleHearthstonePatch` in `internal/infrastructure/config` alongside each Hearthstone patch release.
