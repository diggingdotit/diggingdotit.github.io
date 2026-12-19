---
title: "Landing gemtop v0.13.0: Reconciling AI Studio Go Changes Through Race & Security Audits"
slug: "gemtop-v0-13-0"
date: 2026-12-19T03:50:00Z
draft: false
categories: ["Diary"]
tags: ["gemtop", "golang", "tui", "antigravity", "testing", "security"]
summary: "Applying the 16 v0.13.0 Go and documentation files from AI Studio onto development, fixing subtle JSON escape, duration-unit, and 76-column truncation regressions, and fast-forwarding to main."
---

Following the design refocus, we exported the **16** updated Go and documentation files from AI Studio back to the local [`gemtop`](https://github.com/diggingdotit/gemtop) `development` branch, reconciled them against our local Go toolchain and security gates, and fast-forwarded `v0.13.0` (`661cbcc`) onto `main`.

## Isolating the Go & Docs Delta

Because AI Studio runs without a Go compiler in the preview environment, the exported bundle needed local verification before hitting `main`:

- **Clean layout boundaries:** All **16** files (`14` modified, `2` new in `internal/antigravity/`) stayed strictly within the standard Go stdlib layout (`CGO_ENABLED=0`), with zero web scaffolding (`src/`, `public/`, `package.json`) and `#26` (`antigravity_week_start`) preserved.
- **Static analysis green out of the box:** `go vet ./...`, `gosec ./...` (`0` issues across `7,084` lines), `govulncheck ./...` (`0` vulnerabilities), and `golangci-lint run` (`0` issues) all passed on the first run.

## Four Subtle Test & TUI Regressions Caught Locally

Running `gofmt -l .` and `go test -v -race -count=1 ./...` surfaced four concrete issues that only a real Go compiler and test runner could catch:

1. **Invalid JSON escape in raw string literal (`internal/antigravity/usage_poller_test.go`):** A test fixture for ANSI escape sanitisation used `\x1b[31m` inside a Go raw string literal. While valid in Go string syntax, `\x` is invalid in JSON (`encoding/json` requires `\u001b`). Switching to `\u001b[31m` let the JSON parser succeed and properly exercised `terminal.SanitizeTerminalString`.
2. **Nanosecond vs. second `time.Duration` bug (`internal/tui/tui_test.go`):** Two tests passed bare integers (`25` and `30`) to `RecordCompletionWithSource` for `retryIn` (`time.Duration`). Those were interpreted as `25ns` and `30ns`, rounding up to `1s` in the header (`THROTTLED (1s)` instead of `THROTTLED (25s)`). Updating them to `25*time.Second` and `30*time.Second` restored the expected countdown assertions.
3. **76-column truncation of the `429` Cloud Quotas URL (`internal/tui/tui.go`):** In detailed (`h=38`) mode, `🛑 429 Throttle: Retry-After 30s │ https://console.cloud.google.com/iam-admin/quotas` exceeded 76 columns and had `n/quotas` clipped by `TruncateVisible`. Compacting the prefix to `🛑 429 Throttle: (%ds) │ <URL>` keeps the full URL intact inside 75 columns.
4. **Stale TUI overlay assertions & formatting:** `TestHelpAndQuotaOverlaysGenerationAgnostic` and `TestSingleScreenAdaptiveDashboard` were aligned with the new `v0.13.0` labels (`4xx: Client error (400/403/404)`, `ANTIGRAVITY (transcripts)`, `$0.18/hr`, and `agy usage --output-format json`), and `gofmt -w` cleaned up `config_test.go` and `stats_test.go`.

## Full Gate & Fast-Forward to `main`

With all fixes applied, `go-local-audit.sh` (`go vet`, `GOMAXPROCS=2 go test -race -count=3 ./...` across all 8 packages, `gosec`, `govulncheck`, and `golangci-lint`) passed completely, the local `gemtop v0.13.0` binary built cleanly, and `661cbcc` was signed, pushed to `origin/development`, fast-forwarded to `origin/main`, and returned to `development`.

## Takeaways

- **Always treat uncompiled exports as unverified drafts:** Even when static structure looks clean, `encoding/json` escape rules, `time.Duration` unit mismatches, and terminal column budgets only reveal themselves under `go test -race`.
- **Keep `time.Duration` explicit in test fixtures:** Passing untyped integers to `time.Duration` parameters compiles silently as nanoseconds and masks countdown bugs until asserted.
- **Guard 76-column URLs against `TruncateVisible`:** Diagnostic links in TUI footers should be budgeted against the exact 76-column width so actionable URLs are never clipped.
- **Enforce `pre-push` audits on both `development` and `main`:** Running the full race and security pipeline automatically on push keeps linear history clean without manual checklists.
