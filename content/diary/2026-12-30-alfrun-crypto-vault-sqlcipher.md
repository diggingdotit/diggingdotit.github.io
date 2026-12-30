---
title: "Building Alfrun's Core: Envelope Keys, Streaming AEAD Vault & SQLCipher FTS5"
slug: "alfrun-core-infra"
date: 2026-12-30T02:50:00Z
draft: false
categories: ["Diary"]
tags: ["alfrun", "swift", "cryptography", "sqlcipher", "tdd", "github-actions", "macos"]
summary: "Completing Alfrun's Wave 2 ADRs, adopting hybrid DateVer, splitting CI to beat GitHub's macOS runner queues, and implementing the entire encrypted infrastructure layer via strict TDD."
---

After a macOS upgrade and a quick green local audit on the M4 Mac mini, we put our architecture into action and completed five focused issues in one sweep—taking Alfrun from skeleton targets to a fully tested, encrypted persistence and extraction foundation.

## 1. Finishing Wave 2 ADRs & Adopting Hybrid DateVer

Before writing domain or infrastructure code, we closed out the six-ADR cap for v0.1 by accepting `ADR-0002` (Domain Model, Deduplication, Provenance & Deletion Lifecycle) and `ADR-0006` (SQLCipher Schema, FTS5 Segments & v0.1 Extractors).

Checking GitHub directly paid off on the SQLCipher dependency choice: the community `GRDB-SQLCipher` fork had gone stale (no commits since May 2025), whereas Zetetic's official `sqlcipher/SQLCipher.swift` (`4.22.0`, `swift-tools-version: 6.0`, BSD-style license) is maintained in lockstep with upstream `sqlcipher/sqlcipher`. Wrapping it in a small, auditable Swift 6 `actor` inside `AlfrunInfrastructure` avoided ORM bloat and kept the supply chain clean.

We also adopted a synchronised **hybrid DateVer** (`MAJOR.YYYYMMDD.PATCH`) for the living specification, CLI, and GitHub Releases—starting at `0.20261230.1` until the first verified working binary promotes both to `1.YYYYMMDD.1`, while keeping on-disk format and SQLite `PRAGMA user_version` numbers as plain monotonic integers.

## 2. Two-Tier CI & Fast Local M4 Pre-Push

GitHub's `macos-15` runner pool was heavily backed up, leaving macOS jobs queued for 15+ minutes. Modelled on `gemtop`, we split CI into two workflows:

- **`ci-quality.yml` (`ubuntu-latest`, ~15s, `development` + `main`):** SHA-pinned `gitleaks` and `actionlint`, tracked-file hygiene, and `bash -n` / `shellcheck` / 80-column checks.
- **`ci-macos.yml` (`macos-15`, `timeout-minutes: 30`, `main` only + manual dispatch):** Full Swift 6 build (`-warnings-as-errors`), `--parallel`, `--sanitize=thread` (TSan), `swift format lint --strict`, and `swift build -c release`.

Locally, `scripts/swift-local-audit.sh` gained a `--fast` mode (~4–5s on the M4) for `development` pushes, while pushes to `main` run the full TSan + release build locally before touching GitHub.

## 3. Strict TDD Across Domain, Crypto Vault, SQLCipher & Extractors

Working strictly RED → GREEN with TSan and `swift format lint --strict` on every issue, we built out the entire core:

- **Pure Domain & Narrow Ports (Issue 2):** Validated value objects (`ContentHash`, `OpaqueBlobID`, `CorpusName`, `MediaType`, `SegmentLocator`, `ExtractorInfo`), entities (`Document`, `ProvenanceOrigin`, `Corpus`, `ExtractedSegment`, `PurgeTombstone`), and narrow `Sendable` ISP ports—including renaming our clock port to `WallClock` when TDD caught a collision with `_Concurrency.Clock`.
- **Envelope Keys & 64 KiB Streaming AEAD Vault (Issue 3):** 256-bit `PMK`, `HKDF-SHA256` subkeys (`K_VAULT`, `K_ID`, `K_DB`), checksummed Base32 `RecoveryKey` (`ALFRUN-XXXX-...`), `CommonCrypto` PBKDF2-HMAC-SHA256 (≥600,000 iterations), internal `KeyStore` (`InMemoryKeyStore` + `MacOSKeychainStore`), and `EncryptedVaultStore` with 64 KiB `AES-256-GCM` chunks, opaque HMAC-SHA256 filenames, the 0-byte empty-file rule, atomic `tmp` → `fsync` → `rename`, and adversarial tamper/truncation/swap tests.
- **SQLCipher + External-Content FTS5 (Issue 4):** `SQLCipherStore` actor with an active `PRAGMA cipher_version` check (fail-closed against accidentally linking macOS's unencrypted `libsqlite3`), fail-closed `PRAGMA user_version = 1`, external-content FTS5 kept in sync via triggers, single-transaction deduplication, soft-delete/restore, and audited purge with tombstones. An adversarial test verifies raw `index.sqlite` bytes on disk contain neither `"SQLite format 3"` nor plaintext canary tokens.
- **In-Memory Extractors & Project Workspace (Issue 5):** `.txt`, `.md` (ignoring headings inside fenced code blocks), and `.pdf` (in-memory `PDFKit` tested with synthetic `CoreGraphics` PDFs, zero temp files), plus `.alfrunproj` bundle initialisation, `.metadata_never_index`, `git`-style discovery, passphrase rotation, and POSIX `flock(2)` locking.

By the end of the session, all **38 tests** pass in `--parallel` and `--sanitize=thread` with zero warnings and zero force-unwraps (`NeverForceUnwrap`). Only two issues remain for a working v0.1 CLI: Application use cases (Issue 6) and the Humble CLI + E2E tests (Issue 7).

## Takeaways

- **Verify third-party dependencies directly against GitHub:** Checking `gh api` ruled out a stale community fork immediately and confirmed official `sqlcipher/SQLCipher.swift` tracks upstream on the same day.
- **Reserve scarce macOS CI runners for `main`:** Running fast security and lint checks on `ubuntu-latest` for `development` while relying on local Apple Silicon for `--fast` pre-push feedback turns 15-minute waits into 15-second green ticks.
- **Assert encryption at rest on raw disk bytes:** Checking `PRAGMA cipher_version` on open and scanning the raw `index.sqlite` file for `"SQLite format 3"` and plaintext tokens catches silent linking bugs against system `libsqlite3`.
- **Strict format linting catches real safety bugs:** `swift format lint --strict` with `NeverForceUnwrap` caught five force-unwraps in crypto/codec helpers before a single line reached `development`.
