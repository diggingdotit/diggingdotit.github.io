---
title: "Taking gemtop Public at v0.14.0: Clean Architecture, Live agy /usage Quotas & Open-Source Hardening"
slug: "gemtop-public-launch"
date: 2026-12-22T02:20:00Z
draft: false
categories: ["Diary"]
tags: ["gemtop", "golang", "open-source", "security", "antigravity", "tui"]
summary: "Completing the four-issue Clean Architecture refactor, fixing live agy /usage JSON parsing, refocusing the dashboard strictly on Google/Gemini pools, and publishing gemtop v0.14.0 as a public Apache 2.0 repository."
---

[`gemtop`](https://github.com/diggingdotit/gemtop) is now public on GitHub under the Apache 2.0 licence, launching cleanly on **`v0.14.0`** with zero open issues, zero external Go dependencies (`CGO_ENABLED=0`, Go `1.26`), and a full public-repo security pipeline.

## Finishing the Clean Architecture Series (`v0.13.1`)

Before flipping the visibility switch, we finished all four remaining architecture and hardening issues (`#19`, `#20`, `#22`, and `#23`) on `development` and fast-forwarded each cleanly into `main`:

- **`internal/fsutil` & POSIX confinement (`#19`):** Extracted a zero-dependency leaf package unifying `os.OpenRoot` + `syscall.O_NOFOLLOW` regular-file reads, `os.OpenRoot`-confined atomic `0600` writes, and TOCTOU-safe `0600` permission tightening across `config`, `stats`, and `antigravity.Watcher`. Also split `internal/config` into seven focused files and deduplicated model-prefix lookups with a generic helper.
- **Explicit `*config.Catalog` (`#20`):** Removed all nine mutable package-level globals and `init()` JSON unmarshaling from `internal/config`, introducing consumer-defined interfaces (`stats.PricingAndDeprecationCatalog`, `proxy.KeyProvider`, `tui.QuotaCatalog`) so config tests run cleanly under `t.Parallel()`.
- **Decoupled HTTP Gateway (`#22`):** Moved `NewGatewayHandler` (loopback `Host`/`Origin`/`Sec-Fetch-Site` guards, local CORS preflights, and `/__gemtop/health` + `/__gemtop/status`) out of `cmd/gemtop/main.go` into `internal/proxy/handler.go` behind a narrow `proxy.Telemetry` interface, eliminating duplicated middleware in `tests/integration_test.go`.
- **Decomposed TUI & Testable `run()` (`#23`):** Split the 1,500-line `internal/tui/tui.go` into eight cohesive files (`tui.go`, `ansi.go`, `box.go`, `format.go`, `layout.go`, `views.go`, `plain.go`, `input.go`) with explicit `Renderer` and `PlainLogger` instances, simplified `terminal.SetRawMode() error`, and removed all 17 global flag pointers and `init()` from `cmd/gemtop/main.go`.

## Fixing Live `agy /usage` Parsing & Refocusing on Gemini (`v0.14.0`)

Testing the rebuilt binary locally surfaced two immediate real-world improvements:

1. **Live `agy usage --output-format json` schema (`#30`):** Running `agy usage --output-format json` showed that the CLI nests quota pools under `command.data.groups[].buckets[]` with `window` (`"5h"` / `"weekly"`), `remaining_fraction` (`0.0..1.0`), and optional `reset_time`, rather than top-level `model_groups`. Updating `ParseUsageJSON` immediately brought the live `5h` and `Weekly` quota bars to life.
2. **Gemini-only focus (`v0.14.0`):** Because `gemtop` is built for a solo developer working with Google AI Studio and Antigravity, displaying an untouched `Claude/GPT pool 100% (--)` row was pure visual clutter. Filtering third-party (`Claude`/`GPT`/`3p-*`) pools out of `UsagePoller` and the TUI keeps the dashboard sharp and reclaims a vertical row on `80x24` terminals for active Gemini models.

## Going Public & Open-Source Security Posture

To launch cleanly on GitHub, we pruned the 15 pre-public iterative releases (`v0.8.2`–`v0.13.1`) so **`v0.14.0`** stands as the sole public launch release, added `SECURITY.md`, updated repository metadata and topics, and added five free SHA-pinned GitHub Actions checks:

- **GitHub CodeQL (Go SAST)** and **OpenSSF Scorecard** uploading SARIF results directly to GitHub's Security tab.
- **SLSA Build Provenance Attestations** (`actions/attest-build-provenance`) in `release.yml` for all cross-compiled macOS and Linux binaries.
- **`golangci-lint`** and **`actionlint`** in `ci.yml` so external pull requests face the same Go and workflow lint gates we run locally.
- **`main` branch protection** (required CI + Security checks, linear history, no force-push) alongside GitHub Secret Scanning, Push Protection, Dependabot Security Updates, and Private Vulnerability Reporting.

## Taming OpenSSF Scorecard Alerts (12 to 0)

Flipping the repo public immediately triggered CodeQL (**0 findings**) alongside 12 OpenSSF Scorecard SARIF alerts in the Security tab. Triage split cleanly into real supply-chain wins and solo-maintainer quirks:

- **7 real fixes raised to `10/10` (`cf147fc`):** Scoped write permissions from workflow top-level to `jobs.release.permissions` in `release.yml` (`Token-Permissions`), added direct `https://` GitHub Private Vulnerability Reporting links to `SECURITY.md` (`Security-Policy`), replaced four `@latest` `go install` commands in `ci.yml` and `security.yml` with SHA-pinned official Actions (`raven-actions/actionlint`, `golang/govulncheck-action`, `securego/gosec`, `gitleaks/gitleaks-action`), and added two zero-dependency Go native fuzz tests (`FuzzParseUsageJSON`, `FuzzSanitizeTerminalString`) to satisfy `Fuzzing`.
- **5 solo-maintainer / historical quirks dismissed with audit comments:** `Maintained` (repo under 90 days old), `Branch-Protection` and `Code-Review` (GitHub forbids self-approval on PRs), `CII-Best-Practices` (optional manual survey), and `SAST` (`7/10` solely because two pre-CodeQL Dependabot PRs were the only PRs in the last 30 commits on `main`). Keeping Scorecard SARIF upload active while dismissing non-applicable checks as `won't fix` leaves the Security tab at **0 open alerts** without losing regression detection.

## Takeaways

- **Test against live CLI payloads, not assumed schemas:** Unit tests pass happily against mocked JSON, but one real run of `agy usage --output-format json` immediately revealed the `command.data.groups[].buckets[]` envelope and `remaining_fraction` fields.
- **Go `os.OpenRoot` still follows intra-directory relative symlinks:** Pairing `os.OpenRoot` with `root.Lstat` and `syscall.O_NOFOLLOW` closes the `Lstat`-to-`Open` race window inside the kernel—and relative-symlink test fixtures ensure the guard is genuinely exercised.
- **Scope discipline improves UX:** Dropping third-party `Claude/GPT` quota bars removed noise for a Google/Gemini workflow and freed a full vertical row in `80x24` compact mode.
- **Going public unlocks free supply-chain security:** Guarding public-only jobs (`CodeQL`, `OpenSSF Scorecard`, `SLSA` attestations) with `if: ${{ !github.event.repository.private }}` lets you prepare workflows safely while private and have them activate automatically on launch.
- **Triage Scorecard alerts rather than silencing SARIF:** Fixing the genuine supply-chain items (job-scoped permissions, SHA-pinned Actions, native Go fuzzing) and dismissing solo-maintainer/repo-age checks with clear audit comments keeps the Security tab at zero while preserving automated regression alerts.
