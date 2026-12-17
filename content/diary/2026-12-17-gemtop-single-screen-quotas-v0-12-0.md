---
title: "gemtop v0.11.0 & v0.12.0: Separate Quota Worlds, Adaptive Single-Screen TUI & Signal Filtering"
slug: "gemtop-v0-12-0"
date: 2026-12-17T03:38:00Z
draft: false
categories: ["Diary"]
tags: ["gemtop", "golang", "tui", "usability", "architecture", "release"]
summary: "From v0.10.1 through v0.12.0: separating AI Studio API and Antigravity into independent quota tracks, replacing the tabbed Top-3 box layout with an adaptive single-screen dashboard, and keeping inaccessible or retired models out of active views."
---

Between [`v0.10.1`](https://github.com/diggingdotit/gemtop/releases/tag/v0.10.1) and [`v0.12.0`](https://github.com/diggingdotit/gemtop/releases/tag/v0.12.0), [`gemtop`](https://github.com/diggingdotit/gemtop) went through a rapid usability and architecture overhaul—starting from Clean Architecture state isolation ([`#21`](https://github.com/diggingdotit/gemtop/issues/21)), rethinking how Google AI Studio and Google Antigravity quotas are modelled ([`#17`](https://github.com/diggingdotit/gemtop/issues/17)), and landing on a unified, height-adaptive single-screen terminal dashboard ([`#27`](https://github.com/diggingdotit/gemtop/issues/27), [`#28`](https://github.com/diggingdotit/gemtop/issues/28)).

## Hardening Shutdown, Races & State Boundaries (`v0.10.1` & `#21`)

Before touching the UI, two foundational fixes cleared the runway:

- **Graceful watcher drain & startup `SIGINT` race (`v0.10.1` + `b47c74e`):** `v0.10.1` closed [`#24`](https://github.com/diggingdotit/gemtop/issues/24) and [`#25`](https://github.com/diggingdotit/gemtop/issues/25)—draining the Antigravity watcher via a `sync.WaitGroup` before flushing state or closing `UsageLogger`, decaying `last_429_retry_seconds` dynamically, and rejecting empty `-target` hosts. A subsequent CI failure in `TestBinaryE2E/reset_state_flag` on Linux exposed a subtle startup race where `net.Listen` opened the loopback port before `signal.Notify` was installed; moving signal registration ahead of `net.Listen` fixed it permanently.
- **Lock-free TUI snapshots (`#21`):** Extracted `DiskState` and `StateStore` out of `stats.go`, unexported `GatewayState.mu`, moved pure presentation state (`IsPaused`, `SortBy`, modals, scroll offsets) into `tui.ViewState`, and introduced `DashboardView(now) DashboardSnapshot` with injectable clocks—eliminating external `RLock`/`Lock` calls from the TUI package.

## Why AI Studio and Antigravity Must Never Be Summed (`v0.11.0`, `#17`)

Our initial draft for `#17` aggregated proxied API requests and passively watched Antigravity transcripts into a single `[Σ]` totals box. Reviewing Google's actual quota and billing model showed why that was misleading:

- **Google AI Studio (Gemini Developer API):** Tracked per Google Cloud project using `RPM`, `TPM`, `RPD` (resetting at `00:00 Pacific`), and a rolling 10-minute spend limit on Paid tiers—with **no weekly quota**.
- **Google Antigravity:** Tracked per Google account or Workspace seat on completely separate windows—`5-hour` rolling refills plus a `7-day` weekly ceiling on Personal Pro/Ultra, weekly refreshes on Free/Plus, and Team/PAYG entitlements on Workspace. The only shared case is **BYOK** (bringing a personal AI Studio API key).

In `v0.11.0`, we enabled `-w` / `--watch-antigravity` by default (`-w=false` to opt out), persisted rolling 168-hour `antigravity_hourly` buckets independently of Pacific midnight resets, added `sources_breakdown` to `/__gemtop/status`, and split the UI into two isolated tracks with a `[l]` Quotas & Billing explainer.

## One Adaptive Screen Beats Tabbed Chrome (`v0.12.0`, `#27` & `#28`)

Using `v0.11.0` in anger immediately revealed a usability friction point: switching tabs (`[1]`/`[2]`) to check the other quota pool broke glanceability, whilst rounded box borders, a 5-line header, and a 6-line `[Σ]` box ate 13 lines of an `80×24` terminal before showing a single model.

`v0.12.0` replaces that with a single-screen, signal-first layout:

- **Both tracks on one screen, zero combined totals:** **AI STUDIO API** (`RPM`, `TPM`, `RPD`, `[OK]`/`[WARN]`/`[CRIT]`) and **ANTIGRAVITY** (`5h`/`7d` turns, tokens, cache %) sit as separate sections on the same screen. Idle tracks collapse to a single muted line, donating every remaining row to the active track.
- **Height-adaptive density (`[v]` + `[Tab]`):** Fixed chrome drops from 13 lines to 3. Compact terminals (`h <= 24`) show dense 1-line-per-model tables; standard heights (`25 <= h < 34`) add 5-minute activity sparklines; tall terminals (`h >= 34`) add inline bottleneck capacity bars and expanded `429`/deprecation alerts. `[v]` cycles `Auto → Compact → Detailed`, and `[Tab]` moves `[↑/↓]` scroll focus when both tables overflow.
- **No phantom models in active views (`#28`):** Requests returning `400`, `401`, `403`, `404`, or `410` still increment `Total4xx`, update `LastClientError`, and write to `UsageLogger` if enabled, but no longer pollute active model tables—and any previously active model that starts returning `401`/`403`/`404`/`410` is removed from the active view.

## Takeaways

- **Model quota domains accurately before designing UI totals:** Combining two independent quota pools (`AI Studio` RPM/TPM/RPD vs. `Antigravity` 5h/weekly) into one `[Σ]` box hides limit proximity; keeping them isolated on one screen answers *"Am I near any limit?"* in under a second.
- **Register signal handlers before binding sockets:** Even a sub-millisecond gap between `net.Listen` and `signal.Notify` can surface under `-race` E2E tests when a caller signals immediately after port readiness.
- **Drop decorative chrome on tight terminal budgets:** Trading nested ASCII boxes and fixed `Top 3` caps for compact tables and height-driven density tiers lets `gemtop` show both quota systems cleanly on `80×24` whilst scaling up naturally on tall splits.
- **Separate health diagnostics from active model views:** Client errors like `403 Forbidden` or `404 Not Found` belong in the gateway health strip and audit log, not as `0`-token rows in the active capacity table.
