---
title: "Finishing Alfrun v0.1, Walking-Skeleton Planning & Codifying Engineering Standards"
slug: "alfrun-walking-skeleton"
date: 2027-01-01T03:45:00Z
draft: false
categories: ["Diary"]
tags: ["alfrun", "swift", "architecture", "security", "macos", "ci", "ai-toolkit"]
summary: "Completing Alfrun v0.1 end-to-end, moving Swift CI onto the local M4 runner, adopting an XP-style Walking Skeleton with ADR-0007 hardening, and codifying industry-standards rules globally in ai_toolkit."
---

With Alfrun's encrypted persistence and extraction core already passing under Thread Sanitizer, the next push closed out every remaining v0.1 issue, moved macOS CI onto our local Apple Silicon runner, and turned a candid "what would a sceptic say?" review into both `ADR-0007` and permanent global engineering rules across `ai_toolkit`.

## 1. Closing Out Alfrun v0.1: Weekly Review, Use Cases & Humble CLI

Before wiring up the CLI, we ran a focused remediation pass (`ec37bab`) to resolve weekly review findings across locking, persistence, extractors, and security boundaries, and brought the living specification and ADRs back into exact sync with the code.

From there, the remaining two v0.1 issues fell into place cleanly:

- **Application Use Cases & Narrow Ports (Issue 6):** Implemented all v0.1 use cases in `AlfrunApplication` behind narrow `Sendable` ISP ports (`3–5` methods max), keeping domain entities free of `Codable`, JSON, or SQL concerns.
- **Humble `AlfrunCLI`, `CompositionRoot` & E2E Tests (Issue 7):** Wired `AlfrunCLI` so `CompositionRoot.swift` is the sole file importing `AlfrunInfrastructure` (enforced by architecture tests), delegated all output formatting to a pure `CLIFormatter` and `ExitCodeMapper`, and ensured `SQLCipherStore.checkpointAndClose()` always runs before releasing the workspace `flock`.
- **Password-Manager-Friendly Passphrase Entry:** Instead of `getpass()` (which silently truncates at 128 characters) or an `ALFRUN_PASSPHRASE` environment variable (which leaks via process listings and shell history), interactive prompts use POSIX `termios` echo-off input—so pasting long passphrases from Apple Passwords or other password managers works cleanly—paired with explicit `--passphrase-stdin` for scripting.

## 2. Routing Alfrun's macOS CI to the Local M4 Runner

After seeing how well the local Apple Silicon runner worked on `gemtop`, we registered a dedicated per-project `launchd` runner for `alfrun` and switched `.github/workflows/ci-macos.yml` to `[self-hosted, macOS, ARM64]` on both `main` and `development`. Full Swift 6 builds (`-warnings-as-errors`), `--parallel` tests, `--sanitize=thread`, `swift format lint --strict`, and release builds now run immediately on every push instead of waiting in GitHub's hosted macOS queue.

## 3. Sceptic Audit, Walking-Skeleton Roadmap & `ADR-0007`

Before jumping straight into more file formats, we paused to interrogate our post-v0.1 roadmap from a sceptic's viewpoint. That exercise surfaced three decisive course corrections:

- **Stay on `0.x` with Synthetic & Public Corpora Until the Basic App Works:** Keeping `0.YYYYMMDD.PATCH` strictly on synthetic fixtures and git-ignored public benchmark datasets (`testdata/corpora/`) until the basic macOS GUI app is verified (`1.YYYYMMDD.1`) avoids wasting early iterations on legacy bundle or schema migration code.
- **XP-Style Walking Skeleton (`ADR-0007`):** Rather than deferring the macOS GUI to the end, we sequenced `0.2a` (App-Ready Scaling Spine) → `0.2b` (App-Sandboxed SwiftUI Walking Skeleton) → `0.3` (Real-World Formats & Scale) → `1.YYYYMMDD.1`. For `0.2b`, `AlfrunUI` lives as a standard SwiftPM library target inside `Package.swift`, wrapped by an ultra-thin 1-file `App/Alfrun.xcodeproj` shell using *Sign to Run Locally* (`CODE_SIGN_IDENTITY = "-"`), `NSOpenPanel` + app-scoped bookmarks, and an in-memory window session—deferring paid Apple Developer Team signing until `1.x` while proving real App Sandbox seams early.
- **Pre-Code Industry Best-Practice Audit:** Auditing our plan before writing `0.2a` code caught eight concrete gaps, all folded straight into `ADR-0007` and `SPECIFICATION.md`:
  - SQLCipher defensive mode (`SQLITE_DBCONFIG_DEFENSIVE`, `PRAGMA trusted_schema = OFF`, `PRAGMA temp_store = MEMORY`).
  - `fcntl(fd, F_FULLFSYNC)` (with `fsync` fallback) on critical manifest writes for Apple Silicon NVMe durability.
  - Fail-closed cloud-synced and non-local volume guards (`isUbiquitousItem` / `!volumeIsLocal`) with an explicit `--allow-cloud-path` escape hatch.
  - Scanned/0-text PDF detection (`extractionFailed` rather than silently `.indexed`) plus mutated-byte fuzz tests across extractors.
  - POSIX CLI hygiene (`SIGPIPE` ignored at startup, `NO_COLOR`/TTY awareness, shell completions).
  - macOS sleep and screen-lock auto-lock for the `0.2b` GUI session.
  - Bounded `O(1)` file-descriptor budgets for future `0.3` MBOX splitting (macOS GUI `RLIMIT_NOFILE = 256`) and strict decompression/XXE ceilings for DOCX.

## 4. Codifying Walking Skeleton & Industry Standards in `ai_toolkit`

Both lessons were too valuable to leave trapped inside a single repository. We promoted **Architecture & Delivery (`Walking Skeleton`)** and **Industry Standards & Engineering Best Practices** into `ai_toolkit` (`AGENTS.md`, `ai_personas.md`, `README.md`, and `tools/weekly-code-review.sh`) alongside a concise Swift/macOS enforcement rule in `alfrun/AGENTS.md`. Every new project and weekly review now defaults to open standards, platform HIG, and pre-implementation hardening audits—requiring an explicit ADR whenever a constraint justifies a deviation.

## Takeaways

- **Run a sceptic audit before expanding feature breadth:** Questioning assumptions right after v0.1 caught premature migration risk, macOS sandbox signing friction, and file-descriptor ceilings before a single line of `0.2a` code was written.
- **Prove high-friction platform seams in a Walking Skeleton:** Packaging `AlfrunUI` in `Package.swift` behind a 1-file App-Sandboxed Xcode shell de-risks sandboxing, bookmarks, and sleep auto-lock early without blocking on a paid Developer Team ID.
- **Prefer POSIX `termios` over `getpass()` for CLI secrets:** Echo-off `termios` reads work seamlessly with Apple Passwords and password managers without silent 128-character truncation or environment-variable leakage.
- **Audit against industry standards before writing code:** Checking database defensive pragmas, `F_FULLFSYNC`, cloud-volume guards, `SIGPIPE`, and parser resource bounds at the ADR stage is far cheaper than retrofitting them after release.
