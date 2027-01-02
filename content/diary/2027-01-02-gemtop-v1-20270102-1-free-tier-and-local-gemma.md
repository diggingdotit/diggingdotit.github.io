---
title: "gemtop v1.20270102.1: Free-Tier Antigravity Pools, Pricing Drift & Local Gemma Prep"
slug: "gemtop-v1-20270102-1"
date: 2027-01-02T01:05:00Z
draft: false
categories: ["Diary"]
tags: ["gemtop", "go", "release", "documentation", "local-ai"]
summary: "Fixing false 5h [CRIT] alerts on Antigravity Free tier (#67), landing the Jan 1, 2027 Gemini Flash pricing flip (#66), simplifying README tables, and preparing compact CRUSH.md rules for testing local Gemma via Crush and LM Studio."
---

With the Pro subscription lapsed and `gemtop` switched to the `free` profile, real-world usage immediately surfaced a subtle bug in how missing quota windows are represented — alongside the first real-world trigger of our scheduled Gemini pricing drift check.

## 1. Free-Tier Weekly-Only Antigravity Pool (`#67`)

On the Free plan, `agy usage --output-format json` still reports the **Gemini Models** pool, but only includes a `weekly` bucket (`id: "gemini-weekly"`) and omits both the `5h` bucket and the **Claude and GPT models** group.

Previously, `ParseUsageJSON` left absent windows as the zero-value `AntigravityPoolLimit{RemainingPercent: 0}`. Downstream, `EvaluateQuotaAlerts` read `0%` remaining as `100%` used and fired a false `[CRIT] Gemini pool 5h at 100% used (--)` alert next to a healthy weekly bar.

Adding `Omitted bool` (`json:"omitted,omitempty"`) to `AntigravityPoolLimit` cleanly separates an absent window from an exhausted one:

- `ParseUsageJSON` marks omitted `5h`/`weekly` buckets (and `nil` legacy limits) with `Omitted: true`.
- `evalPoolWindowAlert` skips omitted windows so they never trigger alerts or persist records.
- The TUI renders `5h -- (weekly-only)` (or `Wk --`) aligned with `│ Wk ...` inside the 76-column layout.

## 2. First Scheduled Pricing Drift Check (`#66`)

Right on schedule on 1 January 2027, `.github/workflows/catalog-drift.yml` caught the expiry of promotional pricing for `gemini-3.8-flash` and `gemini-3.6-flash` and opened `#66`. Updating `DefaultConfigJSON` (and the auto-routed `gemini-2.5-pro` test expectation) from `$0.75 / $0.075 / $3.75` to `$1.50 / $0.15 / $7.50` restored `TestDefaultConfigLiveCatalogDrift` to green.

## 3. Clearer Config Docs & 3-Column README Tables

Setting `"default_profile": "free"` in `~/.gemtop.json` works with a 3-line sparse overlay, yet the README only showed one large `"custom"` snippet and missed five `AppConfig` keys (`target`, `api_key`, `refresh_interval_ms`, `default_sort_by`, `usage_log`). Adding a complete 16-key reference table made the schema clear — and switching both the CLI flags and config tables to 3 columns (`Flag | Type | Description` and `Field | Type | Description` with inline defaults) stopped GitHub's `table-layout: auto` from wrapping `--auto-port` and `--profiles-file` next to a wide URL default column.

## 4. Release `v1.20270102.1` & Local Gemma Prep

We cut signed release **`v1.20270102.1`** (`f942aba`), with all six GitHub Actions workflows green (`Release (macOS & Linux)`, `CI (Linux)`, `CI (macOS)`, `Security`, `CodeQL`, and `OpenSSF Scorecard`).

Looking ahead, `#54` (3 additive native Go `testing.F` fuzz targets plus a weekly CI fuzz job) is the cleanest fit for testing local **Gemma** via **LM Studio** and **Crush** on a 24 GB M4 Mac mini. We updated `#54` with a 4-step single-function checklist and added a compact ~1 KB `CRUSH.md` to `ai_toolkit` (symlinked into `~/.config/crush/CRUSH.md`) so global habits stay lightweight inside a 16K–32K local context window.

## Takeaways

- Always distinguish **absent/omitted** fields from **zero** values in API quota parsers; a zero-value percentage looks identical to 100% exhausted.
- Automated pricing-drift checks earn their keep the day a promo window expires.
- Dropping a separate `Default` column in favour of inline defaults inside a 3-column Markdown table keeps GitHub CLI tables readable without HTML or lint overrides.
- A compact `CRUSH.md` (~1 KB) gives local models the essential guardrails without burning context window on full cloud-agent rules every turn.
