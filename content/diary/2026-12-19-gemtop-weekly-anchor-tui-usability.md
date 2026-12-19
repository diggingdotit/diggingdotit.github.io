---
title: "gemtop: Anchored Weekly Quotas, Reset Countdowns & TUI Polish"
slug: "gemtop-weekly-anchor"
date: 2026-12-19T02:13:00Z
draft: false
categories: ["Diary"]
tags: ["gemtop", "golang", "tui", "antigravity", "timezone"]
summary: "Adding per-user anchored weekly quota windows (antigravity_week_start) with embedded tzdata, live reset countdowns, a 5h/wk pace bar, and cleaner terminal rendering in gemtop."
---

Following [`v0.12.1`](https://github.com/diggingdotit/gemtop/releases/tag/v0.12.1), we focused on making [`gemtop`](https://github.com/diggingdotit/gemtop) match real-world quota boundaries and surface reset timing at a glance without cluttering the single-screen dashboard.

## Anchored Weekly Quota Windows (`#26`)

Antigravity's weekly quota reset is per-user (for example, `"Thu 14:00 UTC"`) rather than midnight Pacific or a rolling seven-day window. Previously, `gemtop`'s rolling `7d` sum drifted from the boundary reported by `agy /usage`.

- **Timezone-aware anchor parsing (`6c57ab1`):** Added `AppConfig.AntigravityWeekStart`, embedded `time/tzdata` in `internal/config` so IANA zones resolve reliably everywhere, and implemented `ParseAntigravityWeekStart` (`"Day HH:MM [TZ]"`) plus DST-safe `WeeklyAnchor.WindowBounds`.
- **Non-fatal fallback:** If `antigravity_week_start` is unset or invalid, `cmd/gemtop/main.go` logs a concise warning to `stderr` and falls back to the rolling `7d` window rather than blocking startup.
- **Bucket summation & snapshots:** `GatewayState` now sums `HourlyBucket` totals over the active `[start, nextReset)` cycle and exposes `AntigravityAnchored` and `AntigravityNextReset` in both `DashboardSnapshot` and `/__gemtop/status`.

## TUI Reset Countdowns, Pacing & Visual Polish (`72420a4`)

With the anchor data in place, we tightened the terminal dashboard so reset timing and burst peaks are immediately legible:

- **Live reset countdowns:** The AI Studio header now displays `RPD resets Xh Ym` (`PT XhYm` in compact mode) via `nextPacificMidnight`.
- **5h/wk pacing & rolloff:** When anchored, the Antigravity header switches from `7d:` to `wk:`, and the sub-header replaces the 5-minute sparkline with a `5h/wk` pace bar, `5h rolloff Xh Ym` (oldest active 5h bucket + 5h), and `Wk resets Xd Yh` (or `7d rolling (/usage)` when unanchored).
- **Session peaks & cleaner glyphs:** Added `PeakRPM` and `PeakTPM` high-water marks in `internal/stats`, switched idle sparkline buckets from spaces to `·` and unfilled bar tracks from `░` to `─`, removed the duplicated `Last:` prefix on the expanded health row, and clarified the footer to `[l] Quotas [h] Help`.

All changes were verified locally (`gofmt`, `go vet`, `-race`, `gosec`, `govulncheck`, and `golangci-lint`), split into two signed Conventional Commits on `development`, confirmed green on GitHub Actions, and fast-forwarded to `main`.

## Takeaways

- **Anchor to real reset boundaries when rolling windows mislead:** A simple `"Day HH:MM [TZ]"` config field backed by embedded `time/tzdata` aligns weekly totals with `/usage` while keeping a zero-dependency static binary.
- **Never block startup on optional display config:** Warning once and falling back to rolling `7d` keeps `gemtop` resilient against typos in `~/.gemtop.json`.
- **High-water marks outlast 60-second windows:** Recording `PeakRPM` and `PeakTPM` preserves burst context after the rolling minute decays to zero.
- **Small glyph choices matter on 76-column boxes:** Switching to `·` idle sparklines and `─` bar tracks reduces visual noise without costing a single column.
