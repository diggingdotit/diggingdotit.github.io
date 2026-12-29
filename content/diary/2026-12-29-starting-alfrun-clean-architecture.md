---
title: "Starting Alfrun: Clean Architecture, KISS Cuts & Swift 6 Guardrails"
slug: "starting-alfrun"
date: 2026-12-29T03:59:00Z
draft: false
categories: ["Diary"]
tags: ["alfrun", "swift", "clean-architecture", "security", "macos", "adr"]
summary: "Evaluating a new local-first macOS encrypted document archive brief, renaming it to Alfrun, cutting speculative complexity before writing code, and bootstrapping a Swift 6 modular monolith with local TSan and lint gates."
---

Today marked the start of a new project: a local-first, CLI-first macOS document archive written in Swift 6, designed to preserve private documents and mail archives with immutable canonical originals, system-wide encryption at rest, reproducible full-text search, and replaceable local AI. Rather than jumping straight into code, we spent the session stress-testing the initial architecture brief before a single line of application logic existed.

## 1. Challenging the Brief Before Writing Code

Reviewing the initial brief surfaced two real macOS tensions and a scope trap early:

- **Encrypted SQLite + FTS5 vs. minimal dependencies:** macOS ships `libsqlite3` without encryption, and Apple's frameworks do not provide an encrypted SQLite engine. Sizing the real workload—a few mail archives up to ~20 GB with attachments and fewer than 10,000 standalone documents—puts the SQLite + FTS5 index around 300 MB–1.5 GB. That ruled out an in-memory `sqlite3_serialize` snapshot (multi-second rewrites and gigabyte RAM spikes) and locked in **SQLCipher compiled against Apple `CommonCrypto`** (zero OpenSSL, page-level AES-256 + HMAC, crash-safe WAL).
- **CLI-first vs. macOS App Sandbox:** Standalone SwiftPM binaries cannot use App Sandbox, security-scoped bookmarks, or the Data Protection Keychain without a signed `.app` bundle. Phases 1–3 will run as an unsandboxed least-privilege CLI operating strictly on user-supplied paths, deferring App Sandbox to Phase 4's SwiftUI app.
- **Slimming v0.1:** MBOX + MIME parsing is a multi-week fuzzing surface with no native macOS parser, so v0.1 is scoped to `.txt`, `.md`, and `.pdf` (all native frameworks), `verify`, and `reindex`, deferring `DOCX`, `MBOX`, and formal `backup`/`restore` commands to v0.2.

We also checked GitHub and the web to replace the provisional working name (`galar`, which collides heavily with Pokémon) and settled on **Alfrun** (*Álfrún* — Old Norse *álfr* + *rún*, "secret / hidden wisdom"), which has zero software collisions and types cleanly as a CLI binary.

## 2. A Clean Architecture & KISS Pass Caught a Real Bug

Before committing the specification (`ALFRUN-ARCH-001` v0.9) and the four Wave 1 ADRs (`ADR-0001`, `0003`, `0004`, `0005`), we ran an adversarial pass through the lens of Robert C. Martin's *Clean Architecture*, *Clean Code*, and KISS:

- **Deduplication vs. `purge` invariant bug:** Allowing multiple `Document` entities to share one deduplicated Vault blob meant purging one document could destroy another's canonical original. Enforcing **`1 Document == 1 unique ContentHash` per project** with `1..N` provenance origins and many-to-many corpus links eliminated duplicate search hits and gave clean 1:1 Vault blob ownership.
- **Hiding cryptography behind Application ports:** Removed `CryptoEngine` and `KeyStore` from `AlfrunApplication` and split the fat `MetadataStore` into narrow 3–5 method ISP ports (`DocumentRepository`, `CorpusRepository`, `SearchGateway`, `VaultStore`, `ProjectWorkspaceGateway`).
- **Five YAGNI cuts:** Dropped the unused `staging/` directory and `K_STAGE` subkey, removed speculative v0.2 MBOX fields from v0.1's `Document`, collapsed the 4-state DB ingestion machine into a single SQLite transaction after atomic Vault preservation + in-memory extraction, removed any hidden global project registry (`git`-style bundle discovery instead), and capped v0.1 at six ADRs instead of fourteen.

## 3. Swift 6 Skeleton, Automated Boundary Tests & Local Gates

With Wave 1 ADRs ratified as `Accepted`, we scaffolded the four-target Swift 6 package (`AlfrunDomain` → `AlfrunApplication` → `AlfrunInfrastructure` → `AlfrunCLI`), wired `AlfrunArchitectureTests` to enforce zero `Codable` or framework imports in `AlfrunDomain` and isolate `AlfrunInfrastructure` strictly to `CompositionRoot.swift`, and built a `gemtop`-style local quality pipeline:

- `scripts/swift-local-audit.sh` (`#!/bin/bash`, Google Shell Style Guide, `shellcheck`-clean) running `swift build -Xswiftc -warnings-as-errors`, `swift test --parallel`, `swift test --sanitize=thread` (TSan), Apple's built-in `swift format lint --strict`, and optional `swiftlint`.
- `scripts/hooks/pre-push` enforcing `gitleaks`, tracked-file hygiene, Swift audit, Bash 80-column/`shellcheck`, `yamlfmt`, and `rumdl`.
- Created the private GitHub repository under Apache License 2.0 with `SECURITY.md` and GitHub Actions (`macos-15`) running cleanly on `main` and `development`.

## Takeaways

- **Size the real workload before picking persistence:** Estimating a 300 MB–1.5 GB FTS5 index from <20 GB of mail archives settled the SQLCipher vs. in-memory SQLite debate in five minutes.
- **Review your own spec adversarially before writing code:** A single Clean Architecture + KISS pass caught a deduplication/`purge` invariant bug and cut five pieces of speculative machinery before any Swift existed.
- **Enforce architecture rules in `swift test` from commit one:** Checking `AlfrunDomain` purity and `CompositionRoot.swift` isolation automatically keeps Clean Architecture real rather than aspirational.
- **Apple's Swift 6 toolchain already ships strong local gates:** Built-in `swift format lint --strict`, `-warnings-as-errors`, and `--sanitize=thread` mirror Go's `gofmt`/`go vet`/`go test -race` with zero extra installs.
