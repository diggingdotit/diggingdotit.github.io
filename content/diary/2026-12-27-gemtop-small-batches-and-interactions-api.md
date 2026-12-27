---
title: "Small-Batch Fixes, Source-Scoped Snapshots & Gemini Interactions API Support"
slug: "small-batch-releases"
date: 2026-12-27T02:53:00Z
draft: false
categories: ["Diary"]
tags: ["gemtop", "go", "gemini", "calver", "workflow", "tui"]
summary: "Adopting a one-issue-at-a-time workflow rule, fixing SDK base URL guidance (#32), cleanly separating API and subscription telemetry (#33), and adding native Google Gemini Interactions API support (#34) across two same-day CalVer releases."
---

Before touching any code today, we codified a simple workflow rule into our global agent instructions: **prefer one fix or issue at a time when changes are unrelated.** Small, reviewable batches keep diffs legible, make regressions trivial to isolate, and pair naturally with our low-friction Go-safe CalVer release cadence.

We then worked through three `gemtop` issues in strict sequence across two same-day releases: **`v1.20261227.1`** and **`v1.20261227.2`**.

## 1. Fixing SDK Base URL Guidance (`#32`)

First-time users following `gemtop`'s empty-state banner or `README.md` with Google's official `google-genai` (Python), `@google/genai` (Node.js), or `gemini-cli` were being told to export `GEMINI_API_ENDPOINT`. Those SDKs actually read `GOOGLE_GEMINI_BASE_URL`—meaning anyone copying the quickstart snippet silently bypassed the local proxy and saw zero traffic.

We updated `RenderEmptyState`, added a regression test ensuring `GOOGLE_GEMINI_BASE_URL` is shown (and fits within the strict 24×76 TUI budget), refreshed the `README.md` integration table with a `gemini-cli` row, and corrected the Node.js `@google/genai` snippet to use `httpOptions: { baseUrl }`.

## 2. Source-Scoped Snapshots & Billing Clarity (`#33`)

Although `gemtop`'s TUI already separated pay-per-token AI Studio API usage from subscription-backed Antigravity usage, `-plain` mode and the `/__gemtop/status` JSON snapshot still read from the combined `Models` map—mixing Antigravity turns into AI Studio cost and quota figures.

We debated how to represent subscription-backed Antigravity usage in JSON without breaking typed consumers or cluttering an 80-column terminal. Rather than overloading `estimated_cost_usd` with a string like `"included in sub"`, we kept `estimated_cost_usd` strictly numeric (`0` for Antigravity) and added an explicit `billing_model` field (`"api"` or `"subscription"`) to `SourceSummary`:

- Top-level `StatusSnapshot` totals and `models` now reflect AI Studio API (`proxy`) traffic only.
- `sources_breakdown["antigravity"]` carries `billing_model: "subscription"` with zeroed USD fields, keeping schema stability for future consumers such as a native macOS widget.
- `-plain` logs now emit compact, `<=80`-column subscription-pool lines for Antigravity turns instead of misleading AI Studio RPM/RPD alerts.

With `#32` and `#33` verified (`go-local-audit.sh` green across all 9 packages with `-race -count=3`), we fast-forwarded `main` and tagged **`v1.20261227.1`**.

## 3. Native Gemini Interactions API Support (`#34`)

Google's newer stateful **Interactions API** (`/v1/interactions`, `/v1beta/interactions`, `/v1alpha/interactions`) differs from classic `/models/<id>:generateContent` routes in two ways: the model ID lives inside the JSON body (`"model"`) rather than the URL path, and token accounting uses snake_case fields (`total_input_tokens`, `total_output_tokens`, `total_cached_tokens`, `total_thought_tokens`, `total_tool_use_tokens`, `total_tokens`) inside a `"usage"` object.

We kept `gemtop` strictly native-Google (ignoring third-party OpenAI compatibility layers) and extended `internal/proxy/proxy.go` with escape-safe JSON tail scanning for Interactions routes:

- Extracts `"model"` early in the stream so even `>64 KB` SSE responses preserve the model identifier instead of falling back to `system-or-meta`.
- Maps Interactions snake_case `"usage"` into `stats.UsageMetadata` whilst guarding against prose spoofing (ignoring escaped quotes inside model output text).
- Verified with unit tests and a `>64 KB` SSE end-to-end proxy test, then shipped **`v1.20261227.2`** with all six GitHub Actions workflows (including macOS/Linux release builds, SLSA provenance, CodeQL, and OpenSSF Scorecard) passing green.

## Takeaways

- **One issue per batch pays off immediately:** Working `#32`, `#33`, and `#34` sequentially kept every commit self-contained, reviewable, and safe to ship without waiting on unrelated work.
- **Keep JSON schemas strictly typed and add explicit discriminators:** Keeping `estimated_cost_usd` numeric (`0`) alongside `billing_model: "subscription"` gives both human readers and future typed clients (like a macOS widget) unambiguous data.
- **Stream-safe metadata capture must look at both ends of an SSE response:** For Interactions API SSE streams longer than the 64 KB tail buffer, capturing `"model"` as early chunks pass through prevents model attribution from being evicted before the final `"usage"` event arrives.
- **Documentation bugs are silent onboarding bugs:** A wrong environment variable name (`GEMINI_API_ENDPOINT` vs `GOOGLE_GEMINI_BASE_URL`) produces zero errors—just an empty dashboard—making regression tests on TUI quickstart text well worth having.
