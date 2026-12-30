---
title: "Finishing the gemtop Refactor Series, Fuzzing & Colour-Blind Accessibility"
slug: "gemtop-clean-stats"
date: 2026-12-30T03:06:00Z
draft: false
categories: ["Diary"]
tags: ["gemtop", "go", "refactoring", "security", "accessibility", "tui"]
summary: "Completing the final three Clean Architecture refactor batches (#42–#44) in gemtop, filing a native Go fuzzing issue (#54), and designing colour-blind-safe alert bars for #50."
---

With all open bugs cleared in yesterday's releases, today was about finishing the remaining three batches of `gemtop`'s five-part Clean Architecture refactor (`#42`, `#43`, and `#44`) so the codebase is in a crisp, modular state before adding configurable threshold alerts (`#50`) and multi-key tracking (`#38`).

## 1. Refactor 3/5 (`#42`) — Single-Source File Confinement & Zero-Alloc Transcripts

The first batch tidied up four small pockets of duplication across packages:

- **Confined append helper:** Extracted `fsutil.OpenAppendRegular0600` (`os.OpenRoot`, `O_NOFOLLOW`, `O_NONBLOCK`, `f.Stat().Mode().IsRegular()`, and `0600` enforcement) so `stats.NewUsageLogger` delegates directly to `internal/fsutil` (`+5/-49` lines) and 100% of `os.OpenRoot` syscall handling lives in one package.
- **Zero prompt-content heap allocations:** Split `transcriptEvent` and `transcriptContentEvent` in `internal/antigravity/watcher.go` so `PLANNER_RESPONSE` and `CHECKPOINT` turns never unmarshal multi-kilobyte `"content"` fields onto the heap. Non-settings lines fast-skip unless `USER_SETTINGS_CHANGE` appears in the raw bytes (matching both literal tags and JSON HTML-escaped `\u003cUSER_SETTINGS_CHANGE\u003e`).
- **Shared utilities:** Centralised `America/Los_Angeles` loading into `config.PacificLocation()` (backed by embedded `time/tzdata`) and extracted a `gosec`-provable `scanLastJSONKeyValue` helper in `internal/proxy/proxy.go`.

## 2. Refactor 4/5 (`#43`) — One Rolling Sample Slice & Removing `dupl` Exclusion

Previously, every completed request appended the same `RequestSample` struct into three separate slices (`WindowHistory`, `History5m`, `History10m`) and duplicated pruning loops between recording and periodic recalculation.

- **Single 10-minute slice:** Collapsed all three slices on `ModelStats` into one `Samples []RequestSample` slice processed by a single linear `refreshModelWindows(m, now)` pass that computes 60-second `RPM`/`TPM`/`$/hr`, 5-minute churn, and 10-minute spend together, while `cloneModelViews` slices strictly the last five minutes into `ModelView.History5m` for TUI sparklines.
- **Future-proof tests:** For the new `TestRefreshModelWindowsSingleSlice` test, we deliberately used a fixed reference clock (`now`) with relative offsets and a synthetic `"test-model"` ID (zero catalogue coupling), so it will never rot as calendar dates advance or Gemini models retire.
- **Lint tightening:** Reusing `buildSourceSummary` inside `GatewayState.Snapshot()` eliminated the 35-line duplicate summation loop, allowing us to remove the `dupl` linter exclusion for `internal/stats/stats.go` (`-28` net lines, `0` issues in `golangci-lint`).

## 3. Refactor 5/5 (`#44`) — Splitting the 1,470-Line Monolith

The final refactor batch decomposed `internal/stats/stats.go` into four cohesive domain files matching `internal/config` and `internal/tui`:

- `types.go` (`311` lines) — telemetry DTOs, constants, and sanitization helpers
- `window.go` (`265` lines) — rolling-window updates and `ComputeModelRunway`
- `antigravity_state.go` (`223` lines) — 5h/7d `HourlyBucket` aggregation and quota cloning
- `gateway_state.go` (`678` lines) — `GatewayState` lifecycle, recording, and snapshots

Retiring the legacy combined `GatewayState.Models` map (and `DashboardSnapshot.Models`) removed double-accounting, double-pruning, and all six fallback branches across `stats`, `store`, `tui`, and `cmd/gemtop`, while keeping the public `/__gemtop/status` JSON contract untouched.

## 4. Adversarial Testing & Colour-Blind Accessibility

Before wrapping up, we reviewed two forward-looking quality questions:

- **Adversarial testing (`#54`):** `gemtop` already has strong boundary tests, two Go fuzz targets (`FuzzSanitizeTerminalString`, `FuzzParseUsageJSON`), and a weekly adversarial code review, so heavy external harnesses would be overkill. However, adding three native `testing.F` fuzz targets on our untrusted-input parsers (`Extract*` stream tail, `isAllowedHost`/`validateOriginHeaders`, and `parseTranscriptLine`) plus a short scheduled `-fuzztime=10s` CI run gives high-value coverage *before* `#38` adds multi-key header/path parsing.
- **Accessibility for `#50`:** Previewing ANSI 16-colour palettes directly in a real terminal paid off immediately. We chose **Green / Bold Yellow / Bold Red** (respecting user terminal themes and `NO_COLOR`), caught that shaded `▓` blocks had poor legibility in terminal fonts, and locked in solid `█` bars paired with non-colour inline `!` / `×` markers and `[WARN]` / `[CRIT]` banner text so states stay unmistakable under red-green colour blindness and monochrome displays.

## Takeaways

- **Split after consolidating, not before:** Collapsing triple-stored sample slices (`#43`) before breaking `stats.go` into four domain files (`#44`) kept every diff small, clean, and easy to verify.
- **Decouple unit tests from real-world clocks and model catalogues:** Using injected reference timestamps and synthetic model IDs keeps rolling-window tests permanently green across model launches and pricing changes.
- **Test terminal glyphs in a real terminal, not in your head:** Live-previewing the alert palette immediately revealed that `▓` was hard to read, saving a follow-up UI fix before a single line of `#50` was written.
- **Put fuzzers in place before expanding the parser surface:** Scheduling `#54` right before `#38` means new multi-key header and path parsing lands straight into an existing fuzzing safety net.
