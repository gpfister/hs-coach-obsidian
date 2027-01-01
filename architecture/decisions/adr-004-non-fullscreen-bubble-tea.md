---
title: "ADR-004: Non-Fullscreen Bubble Tea Terminal UI"
status: Accepted
date: 2027-01-01
tags:
  - adr
  - tui
  - bubble-tea
---

# ADR-004: Non-Fullscreen Bubble Tea Terminal UI

## Status
**Accepted**

## Context
`hscli monitor --local-db --verbose` renders real-time Hearthstone game events in the user's terminal. Fullscreen alternate-screen TUIs (`tea.WithAltScreen()`) clear or hide terminal scrollback, making it harder for players and power users to inspect prior events, copy log lines, or compose CLI workflows alongside other terminal commands.

## Decision
Use **Charmbracelet Bubble Tea** (`github.com/charmbracelet/bubbletea`) strictly in **non-fullscreen** mode (explicitly omitting `tea.WithAltScreen()`), with reusable TUI primitives (`monitor_model.go`, `styles.go`) centralized under `internal/adapter/cli/tui/`.

## Consequences
- **Positive**: Preserves native terminal scrollback, supports clean `Ctrl+C` / `q` interruption via `context.Context`, and keeps CLI output ergonomic in both interactive and piped/logged terminal sessions.
- **Negative**: UI layouts must be designed for inline streaming/compact status rendering rather than full-viewport multi-pane dashboards.
