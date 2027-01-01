---
title: "ADR-002: FSL-1.1-MIT Licensing & Copyright Headers"
status: Accepted
date: 2027-01-01
tags:
  - adr
  - licensing
  - fsl-1.1-mit
---

# ADR-002: FSL-1.1-MIT Licensing & Copyright Headers

## Status
**Accepted**

## Context
The `hs-ai` workspace (`hs-coach-cli` and `hs-coach-obsidian`) is developed as public GitHub repositories (`github.com/gpfister/hs-coach-cli`, `github.com/gpfister/hs-coach-obsidian`) while requiring source-available protection against commercial competing hosted services prior to eventual open-source conversion.

## Decision
Adopt **FSL-1.1-MIT** (Functional Source License, Version 1.1, MIT Future License with two-year conversion to MIT) across all `hs-ai` repositories:
- **Copyright Holder**: **Greg PFISTER**
- **Copyright Year**: **2027**
- **Mandatory Header**: Every Go source file and applicable manifest must include `Copyright (c) Greg PFISTER. FSL-1.1-MIT.`.
- **CLI Visibility**: `hscli version` must output `Copyright (c) Greg PFISTER. FSL-1.1-MIT.`.

## Consequences
- **Positive**: Clear, uniform licensing across all workspace repositories and build artifacts; automatic conversion to MIT after two years per FSL-1.1-MIT terms.
- **Negative**: Requires consistent header enforcement across all newly created source files and manifests (documented in `hs-ai/AGENTS.md`).
