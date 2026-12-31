---
title: "Shipping gemtop v1.20261230.1, Honest 5h/7d Windows & Pinning macos-15"
slug: "gemtop-v1-20261230-1"
date: 2026-12-31T00:12:00Z
draft: false
categories: ["Diary"]
tags: ["gemtop", "go", "release", "tui", "ci", "security"]
summary: "Triaging the weekly adversarial review (#56), fixing four real bugs (#57–#60), shipping honest 5h/7d Antigravity tables in v1.20261230.1, cleaning up dead shims (#61), and pinning macos-15 in GitHub Actions."
---

Today started with the weekly automated code review (`#56`) landing on `gemtop` and turned into a full release cycle: four real bug fixes, a cleaner Antigravity model table, a signed `v1.20261230.1` release, a post-release dead-code sweep, and a fix for congested GitHub macOS runners.

## 1. Triaging `#56` & Fixing Four Real Bugs (`#57`–`#60`)

Rather than lumping everything into one mega-PR, we cross-checked `#56` against existing issues, filed four focused bug issues for the net-new findings, and landed each with targeted regression tests:

- **Proxy-only HTTP counters (`#57`):** Guarded `Total2xx`/`4xx`/`429`/`5xx`, `Last429*`, and `LastClientError` updates in `RecordCompletionWithSource` behind `SourceProxy`, so Antigravity transcript completions no longer inflate proxy HTTP status metrics.
- **Streaming error parsing (`#58`):** Added `extractUpstreamErrorMessage` using `scanLastJSONObject` so `IsZeroQuota429` and `ExtractErrorMessage` handle `:streamGenerateContent` JSON arrays and SSE error frames, not just single top-level REST JSON objects.
- **Silent startup permission hardening (`#59`):** Removed direct `os.Stdout` prints from `config.EnsureSecureConfigPermissions`, enforced `0600` on both `--config` and `--profiles-file` before the TUI boots, and routed invalid `antigravity_week_start` values into the TUI status banner instead of corrupting terminal output.
- **`-plain` logger parity (`#60`):** Added `RPD` threshold checks (`80%` `WARN`, `90%` `CRIT ! NEAR LIMIT`) and non-2xx HTTP status overrides (`THROTTLED` for `429`, `ERROR` for `>= 400`) to `internal/tui/plain.go` so headless logs match the interactive dashboard.

## 2. Honest `5h` / `7d` Tables (`#55`), Spec Sync (`#49`) & Release `v1.20261230.1`

Previously, an Antigravity model with no activity in the last five hours silently fell back to showing its 7-day totals in the `5h` columns—and stale `TPM` values could still surface as an active burn rate.

- **Explicit `7d TOK` column:** Removed the `Window7d*` fallback in `AntigravityModelSummary` and `renderAntigravitySection`, added a dedicated `7d TOK` column inside the 76-column TUI budget, guarded `TPM`/burn behind active `5h` activity, and sorted active `5h` models ahead of `7d`-only models within each provider pool.
- **Midnight rollover hygiene:** Updated `CheckMidnightRollover` (`00:00 PT`) to refresh 10-minute windows and prune idle proxy models (`len(Samples) == 0`) alongside stale `>7d` Antigravity rows.
- **Docs, SVG & signed release:** Synced `SPECIFICATION.md`, `README.md`, `AGENTS.md`, and `docs/architecture.svg` (`#49`), ran local smoke tests against the compiled binary, and pushed signed tag `v1.20261230.1`. All Linux CI, Security, CodeQL, OpenSSF, and Release workflows passed.

## 3. Dead-Code Sweep (`#61`) & Escaping `macos-26` Runner Queues

With the release out, we split the remaining `#56` refactor items into `#61`–`#63`, closed `#56`, and knocked out `#61` straight away:

- **Zero dead shims (`#61`):** Removed obsolete exported helpers, write-only fields, and legacy shims across `stats`, `tui`, `config`, and `cli`; reused `topSummary` via `maps.Clone` in `GatewayState.Snapshot()`; and moved `Throttled`, `RetryRemainingSec`, and `Spend10mWarnExceeded` onto `DashboardSnapshot` so the TUI and `/__gemtop/status` share one set of health predicates.
- **Pinning `macos-15` in CI:** GitHub's `macos-latest` label already routes to `macos-26-arm64`, where queued jobs have been timing out and auto-cancelling after 15 minutes. Pinning `.github/workflows/ci-macos.yml` to `macos-15` (supported until August 2027) with a `workflow_dispatch` choice for `macos-26` keeps macOS builds available without blocking routine pushes.

## Takeaways

- **Triage automated reviews into small, testable issues:** Splitting `#56` into four targeted bug fixes (`#57`–`#60`) and three follow-up refactors (`#61`–`#63`) kept every commit reviewable and let us ship `v1.20261230.1` without holding fixes behind large restructures.
- **Never mask empty rolling windows with longer-window fallbacks:** Showing an explicit `7d TOK` column alongside honest `0` values for idle `5h` windows is immediately clearer than substituting `7d` numbers into a `5h` slot.
- **Keep TUI startup stdout clean:** Returning permission-change metadata from `EnsureSecureConfigPermissions` instead of printing directly avoids garbling raw-mode terminals and makes startup behaviour trivially testable.
- **Watch floating CI runner labels:** `macos-latest` quietly shifting to `macos-26-arm64` explained weeks of 15-minute queue cancellations; pinning `macos-15` with a manual override gives predictable CI with an easy upgrade path.
