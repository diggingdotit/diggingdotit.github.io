---
title: "Dual Quota Pools, Clearing Every Open Bug & Cutting #nosec in Half"
slug: "zero-bugs"
date: 2026-12-29T03:55:00Z
draft: false
categories: ["Diary"]
tags: ["gemtop", "go", "tui", "tdd", "security", "refactoring"]
summary: "Shipping v1.20261229.1 and v1.20261229.2 to add the Antigravity Claude quota pool, resolve all five open bugs with TDD, and drop the repository's #nosec count from two to one."
---

Yesterday's live code review and backlog audit left `gemtop` with five open bugs and a clear user-facing gap: when the Gemini five-hour pool ran out and we switched to Claude, the Antigravity table showed Claude token burn while the quota header hid the Claude pool altogether. Today was about closing every single bug and shipping two clean releases.

## 1. `v1.20261229.1` — WebSocket Upgrades and the Claude Quota Pool

We started with the two highest-impact items (`#45` and `#51`):

- **WebSocket `101` passthrough (`#45`):** `ModifyResponse` wrapped every response body in `InspectingReadCloser`, which broke `http.StatusSwitchingProtocols` connection hijacking. A reproducing hijack test confirmed `502 Bad Gateway` first; returning early on `101` (after CORS headers) made the upgraded stream pass cleanly.
- **Dedicated Claude pool bar (`#51`):** `agy usage --output-format json` already reports both `Gemini Models` and `Claude and GPT models`, omitting `reset_time` when a pool sits at `100%`. Removing the third-party filter brought the Claude pool bar right below Gemini, aligned the column dividers for `(--)`, and collapsed gracefully when absent.
- **Future-proof model grouping:** Seeing Claude and Gemini models interleaved in the Antigravity table looked noisy, so we added a primary pool rank (`0` if the model ID contains `gemini`, `1` for everything else). Matching on the Gemini family instead of a hardcoded vendor list means future third-party models group cleanly without maintenance, and unit tests use synthetic IDs so they never go stale.
- **Layout discipline:** We considered adding colons to reset countdowns (`3h:39m`), but keeping the compact `(3h39m)` / `(1d19h)` format preserved four spare columns on the 76-column bar for upcoming threshold alert badges (`#50`).

## 2. `v1.20261229.2` — Clearing All Four Remaining Bugs

With the dual-pool UI shipped, we worked through `#40`, `#46`, `#47` and `#48` in small, test-first commits:

- **Shared foundations (`#40`):** Threaded `allowed_hosts` into `Origin` validation so custom host entries no longer fail CORS checks, extracted a single `resolveFrameLayout` helper shared by rendering and scroll-bound clamping (fixing an off-by-one drift when config or spend warnings expand the health bar), rendered immediately on startup instead of showing a one-second blank screen, and routed shutdown warnings to injected `stderr` strictly *after* restoring the terminal.
- **Accurate proxy error classification (`#46`):** Client cancels (`context.Canceled`) no longer inflate `Total5xx` or overwrite `LastClientError`, and upstream timeouts now return `504 Gateway Timeout` instead of `502`.
- **Consistent Pacific midnight rollover (`#47`):** Midnight rollover previously zeroed `RPD` only, leaving daily spend and status totals cumulative while a restart discarded them. Rollover now zeroes daily AI Studio counters and status totals at 00:00 Pacific while leaving Antigravity's rolling 5h/7d buckets untouched.
- **Transcript attribution hardening (`#48`):** Model-switch parsing in the fallback branch now requires explicit `<USER_SETTINGS_CHANGE>` tags and validates extracted IDs with `config.IsValidModelID`, blocking quoted prose or tool output from retargeting attribution.

## 3. Refactor 2/5 — Dead Code Out, `#nosec` Down to One

After `v1.20261229.2` passed all six GitHub Actions workflows, we took one quick structural pass (`#41`): deleting seven unused production symbols and legacy wrappers (`-108` net lines) and replacing a 24-line hand-rolled `intToString` with `strconv.Itoa`. Removing unused `SaveAppConfig` eliminated the `#nosec G117` annotation, leaving just **one** audited `#nosec` (`G103` for the POSIX `TIOCGWINSZ` ioctl) across the entire repository.

## Takeaways

- **Invert grouping rules instead of maintaining vendor lists:** Ranking `"gemini"` first and everything else second stays accurate as new providers appear, and tests can use synthetic IDs.
- **Reproduce the bug in a failing test first:** Every fix today (`101` hijack, scroll-bound drift, cancel/timeout 5xx, midnight rollover, transcript spoofing) proved itself red before a line of production code changed.
- **Fix shared foundations before building features on top:** Unifying the TUI frame-budget and config-warning plumbing in `#40` gives the upcoming threshold alerts (`#50`) a single place to plug in.
- **Deleting unused code improves security:** Retiring dead persistence code cut the repo's `#nosec` count in half without losing a single capability.
