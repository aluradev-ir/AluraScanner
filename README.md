# Alura Scanner

<p align="center">
  <strong>Consent-first security analysis for FiveM & VMP roleplay communities.</strong>
  <br />
  Helping server teams review explainable evidence — with player consent and human decision-making at the center.
</p>

<p align="center">
  <a href="https://aluradev.ir">Alura Development</a>
  ·
  <a href="https://github.com/aluradev-ir">GitHub</a>
</p>

---

## Overview

**Alura Scanner** is a security investigation platform being developed for FiveM and VMP roleplay communities. It is designed to give server teams a structured way to review technical indicators and submitted reports without turning scanner output into an automatic ban decision.

This repository is the **public product showcase**. It contains product information only — no application source code, private infrastructure configuration, signing keys, release binaries, or internal development history.

> **Development status:** Active development / preview. The current implementation includes a central API foundation, organization and licensing workflows, Manager and Checker desktop clients, encrypted report handling, and an initial consent-based local Lua analysis workflow. It is not yet a complete full-system or live anti-cheat scanner and is not presented as production-ready.

## Product experience

Alura Scanner is organized around three desktop experiences and a central service:

| Component | Purpose |
| --- | --- |
| **Alura Master Admin** | Internal administration for organizations, licenses, and administrative operations. |
| **Alura Scanner Manager** | Organization owners and administrators manage members, devices, scan sessions, and reports. |
| **Alura Scanner Checker** | Players review the requested scope, explicitly consent, and select Lua files for local analysis. |
| **Alura Central API** | Handles authentication, licensing, session lifecycle, organization boundaries, and report workflows. |

### How a scan session is intended to work

1. An organization administrator creates a time-limited, one-time scan session.
2. The player opens Checker and reviews the organization and requested scope.
3. The player explicitly chooses whether to proceed.
4. In the current preview, the player selects Lua files for local static analysis.
5. The player separately decides whether to submit the resulting report.
6. Authorized organization members can review submitted reports.

The Checker does not execute selected Lua files and does not upload the source files as part of the current analysis workflow.

## Current capabilities

- Organization-aware authentication and role-based access.
- License verification using signed license artifacts.
- One active Manager device per organization.
- One-time Checker session codes with expiry and server-side lifecycle tracking.
- Explicit consent before local file analysis.
- Local static analysis of player-selected Lua files.
- Evidence-oriented findings intended for human review.
- Encrypted report storage and organization-scoped report access.
- Audit-oriented administration and session history.

## Current analysis scope

The current Checker preview is deliberately limited to Lua files that the player manually selects. File count, file size, and input validation limits apply.

**The following capabilities are not represented as complete or available in the current preview:** whole-system inspection, process or memory inspection, live telemetry, automatic game-directory discovery, compiled/encrypted payload analysis, and deep forensics.

A session label such as “Full” or “Live” should not be interpreted as proof that those broader scan capabilities are already implemented.

## Privacy and safety principles

- Consent is required before the current local scan workflow begins.
- Report submission is a separate choice from running the local analysis.
- Source Lua files are not uploaded by the current Checker analysis workflow.
- Findings are indicators for investigation, not proof of misconduct.
- Scanner output does not automatically ban players.
- No kernel driver, stealth operation, process injection, credential harvesting, or private-message collection is part of the product scope.

## Screenshots

Authentic screenshots of the current desktop applications will be added here after the project team publishes approved captures. No mockups or unrelated images are presented as real product screenshots.

## Project status

Alura Scanner is under active development. The public showcase is intended to explain the product direction and current preview scope; it is not a download page or a claim of release readiness.

Before a production release, the project still requires broader scan-module implementation, staging validation, visual and accessibility review, signed Windows releases, secure update verification, operational key management, and external security review.

## Links

- **Developer:** [Alura Development](https://aluradev.ir)
- **GitHub:** [aluradev-ir](https://github.com/aluradev-ir)
- **Private development repository:** Not linked publicly.

---

<p align="center">
  <sub>© Alura Development. Alura Scanner is an actively developed product.</sub>
</p>
