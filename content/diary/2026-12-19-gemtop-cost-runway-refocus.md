---
title: "Refocusing gemtop Around Cost Clarity, Runway & Official agy /usage Quotas"
slug: "gemtop-cost-runway"
date: 2026-12-19T03:00:00Z
draft: false
categories: ["Diary"]
tags: ["gemtop", "golang", "tui", "antigravity", "cost", "ai-studio"]
summary: "Pulling the latest gemtop GitHub release into AI Studio and refocusing v0.13.0 around 4-way token cost splits, time-to-limit runway, and official agy usage --output-format json quota polling."
---

With the weekly anchor and TUI polish shipped to `main`, we pulled the latest [`gemtop`](https://github.com/diggingdotit/gemtop) release into AI Studio to prototype the next major step (`v0.13.0`): turning `gemtop` from a passive traffic counter into a real-time quota and cost-saving cockpit.

## Why Raw Token & Request Counts Aren't Enough

Reporting raw `RPM`, `TPM`, and total tokens hides the failure modes that actually hurt during high-throughput AI Studio runs and Antigravity agent loops:

- **Cold cache misses (20× input cost):** Two sessions with identical token totals can have wildly different bills depending on cache hit rate.
- **Hidden reasoning bloat:** `ThoughtsTokenCount` is billed at output rates, yet often sits invisible inside aggregate totals.
- **1:1 `TPM` saturation on cached reads:** Cached prompt tokens get a ~95% USD discount, but Google rate limits still count total input tokens 1:1 against `TPM`.
- **Past peaks vs. remaining runway:** Knowing `Peak: 28 RPM` or a synthetic `5h/wk` ratio tells you what happened earlier; knowing `Runway: 19m TPM` or `10m Spend: $0.42` lets you intervene before hitting `429 RESOURCE_EXHAUSTED`.

## The `v0.13.0` Refocus Architecture

1. **Hybrid Antigravity Telemetry (`agy /usage` + Transcript Tailing):**
   - Poll `agy usage --output-format json` on a configurable **15-second default cadence** (`antigravity_usage_poll_seconds`, 5-second safety floor, `0` to disable) via a zero-dependency process runner (`exec.LookPath`, fixed argument slice, 5-second timeout, 64 KB stdout cap, single-flight guard).
   - Render official `Gemini pool` and `Claude/GPT pool` 5-hour and weekly remaining `%` bars alongside reset countdowns, while keeping read-only local transcript tailing for live per-model `tok/m` burn and cache efficiency.
   - Fall back explicitly to `agy /usage: unavailable (local transcript burn only)` when `agy` is missing, unauthenticated, or running in BYOK mode.
2. **4-Way Token Cost Split & Time-to-Limit Runway:**
   - Extend `RequestSample` to track **Uncached Input**, **Cached Read**, **Visible Output**, and **Thinking** tokens plus computed micro-dollars across `1m`, `5m`, `10m`, and daily windows.
   - Surface `$/hr`, `$ today`, `10m Spend`, `$ saved via caching`, `HOT +X%` churn spikes, and per-model bottleneck `RUNWAY` (`19m TPM`, `SAFE`) using embedded baseline Gemini 4 pricing overridable in `~/.gemtop.json`.
3. **Pruned 76-Column TUI & AI Studio Web Preview Parity:**
   - Drop the synthetic `5h/wk` ratio bar and idle noise in favour of official pool bars, cost splits, and runway—keeping compact (`h <= 24`), standard (`25..33`), and detailed (`h >= 34`) density modes aligned across both the Go TUI and the interactive AI Studio web preview simulator.

## Takeaways

- **Separate billing math from rate-limit math:** Discount cached reads in USD calculations while counting them 1:1 against `TPM` so `gemtop` never gives a false sense of quota headroom.
- **Pair official CLI snapshots with local transcript velocity:** `agy usage --output-format json` gives authoritative pool percentages and resets, while 1.5-second transcript tailing supplies live per-model burn without waiting on upstream polls.
- **Design for explicit degradation:** When `agy` is absent or in BYOK mode, say so directly in the header rather than fabricating percentages.
- **Prototype UI parity early, keep Go as the contract:** Pulling the latest GitHub release into AI Studio lets us iterate rapidly on the 76-column cockpit and interactive simulator together before landing clean stdlib Go back to `development`.
