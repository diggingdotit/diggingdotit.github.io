---
title: "gemtop v0.8.6: Loopback CORS, Local Telemetry & TUI Scrolling"
slug: "gemtop-v0-8-6"
date: 2026-12-05T01:55:00Z
draft: false
categories: ["Diary"]
tags: ["gemtop", "golang", "security", "tui", "cors", "svg", "gemini-4"]
summary: "Shipping gemtop v0.8.6 with loopback CORS preflight support, local health and status JSON endpoints, TUI viewport scrolling, gosec bounds hardening, and an editable SVG architecture diagram."
---

A steady feature and polish session on `gemtop` closing three roadmap issues (`#6`, `#7`, and `#8`) and shipping `v0.8.6`, while keeping `v0.9.0` reserved for the passive Antigravity transcript watcher (`#5`). Pausing mid-way for a dedicated code review, concurrency stress pass, and documentation audit caught both a `gosec` static-analysis failure and a subtle resize-scrolling bug before anything touched `main`.

## Loopback CORS Without Weakening CSRF Guards

Even when both a frontend dev server (`http://localhost:3000` or `http://localhost:5173`) and `gemtop` (`http://localhost:8080`) run on the same machine, browsers treat a different port as cross-origin. Because Gemini inference requests use `POST` with `Content-Type: application/json` and headers such as `x-goog-api-key`, the browser fires an `OPTIONS` preflight first. Previously, `gemtop`'s loopback guards allowed the origin, then forwarded the `OPTIONS` request straight upstream — risking preflight failures while inflating request and RPD counters.

To close Issue `#6` without loosening anti-CSRF isolation:

- Extracted `newGatewayHandler` in `cmd/gemtop/main.go` to intercept `OPTIONS` preflights from verified loopback origins locally with `204 No Content`, echoing the exact validated `Access-Control-Allow-Origin` alongside `Access-Control-Allow-Methods`, `Access-Control-Allow-Headers`, and `Vary` headers (never `*`, and never touching upstream or stats).
- Normalised `Access-Control-Allow-Origin` and deduplicated `Vary: Origin` inside `ReverseProxy.ModifyResponse` and `ErrorHandler` so an upstream wildcard (`*`) never produces duplicate CORS headers that browsers reject, while `502` errors remain readable to local frontends.
- Tightened `proxy.IsAllowedOrigin` to require `http` or `https` schemes with no userinfo, path, query, or fragment, keeping external origins and `Sec-Fetch-Site: cross-site` requests strictly `403 Forbidden`.

## Local Health & Live Telemetry Endpoints

Issue `#7` exposed two internal endpoints — `/__gemtop/health` and `/__gemtop/status` — behind the exact same `Host`, `Origin`, and `Sec-Fetch-Site` guards so shell scripts, `tmux`, SketchyBar, and local dashboards can query `gemtop` directly without proxying upstream or polluting RPD counts.

Rather than reading potentially stale 1-second ticker fields on `/__gemtop/status`, I added `GatewayState.Snapshot` in `internal/stats`, which recalculates rolling 60-second and 5-minute windows under a single mutex lock and returns a deep-copied JSON snapshot (`rpm`, `tpm`, `rpd`, `churn_percent`, token breakdowns, and HTTP status counts). Non-`GET`/`HEAD` requests return `405 Method Not Allowed` so internal paths never leak upstream.

## TUI Viewport Scrolling & Input Hardening

When more than two or three models are active, earlier builds collapsed lower-ranked models into a single summary line. For Issue `#8`, I added `ScrollOffset` to `GatewayState`, deterministic model-name tie-breaking when scores match, a right-aligned scroll position indicator (`[2-3/5 ↑/↓ j/k]`) in `RenderTopModelsSection` that preserves the strict 24-line compact budget, and `HandleKeypressesFromReader` supporting `j`/`k`, ANSI CSI/SS3 arrows (`\x1b[A`, `\x1b[B`, `\x1bOA`, `\x1bOB`), and `Ctrl+L` redraws.

Running an explicit review and CI security check before moving on surfaced three worthwhile catches:

- **Swallowing full CSI sequences:** Reading byte-by-byte from raw stdin meant a stray Right Arrow (`\x1b[C`) would previously close overlays on `\x1b`, ignore `[`, and interpret `'C'` as `[c]` Clear — wiping session counters. Scanning CSI sequences through their final byte (`0x40`–`0x7E`) prevents non-vertical escape sequences from leaking into literal keybindings.
- **Satisfying `gosec` `G602` without `#nosec`:** CI's `gosec` scan flagged `buf[i+1]` and `buf[i+2]` when guarded only by `n` from `io.Reader.Read(buf)`, since static analysis cannot prove a custom reader won't return `n > len(buf)`. Clamping `n` to `len(buf)` and slicing `data := buf[:n]` with `len(data)` guards made bounds safety provable with zero suppressions.
- **Pre-clamping on terminal resize:** During the manual diff review, I spotted that scrolling to the bottom in 24-line mode (`offset = 3` for 5 models, `pageSize = 2`) and then enlarging the terminal (`pageSize = 3`, max offset `2`) left `ScrollOffset` at `3`, making the first `k`/`↑` press step from `3` to `2` with no visible movement. Pre-clamping `ScrollOffset` to the current `pageSize` before applying the delta fixed the dead keypress.

## Editable SVG Architecture & Friction-Free Quickstart

For `README.md`, I replaced the old ASCII architecture block with a self-contained `7.7 KB` vector diagram (`docs/architecture.svg`). Unlike a raster image that drifts silently across releases, plain XML with grouped `<g id="...">` nodes keeps Retina sharpness while making future pipeline additions (such as `-watch-antigravity`) clean, reviewable text diffs. I also logged Issue `#10` to capture standing doc-sync and zero-dependency invariants in a repo-root `AGENTS.md` next.

Before fast-forwarding `development` into `main` and pushing signed tag `v0.8.6`, I did one more pass over `README.md` to strip out subtle onboarding assumptions: moved a numbered `Contents` index above the diagram, moved **Options & CLI Flags** up beneath setup, added a direct pointer to Google AI Studio and Google's official API key guide, and replaced `sudo cp ... /usr/local/bin/` with user-owned `~/bin` `PATH` instructions.

## Takeaways

- **Pause for a review and stress pass between feature clusters:** Stopping after three core proxy/TUI changes — rather than rushing straight into a new subsystem — caught both a static-analysis issue and a resize UX bug while context was fresh.
- **Normalise CORS headers in `ModifyResponse`, not before `ReverseProxy.ServeHTTP`:** Setting `Access-Control-Allow-Origin` on the `ResponseWriter` beforehand risks duplicate header values if upstream also emits `*`; overwriting inside `ModifyResponse` guarantees a single verified loopback origin.
- **Consume complete ANSI CSI sequences in raw-mode key loops:** Naive byte-by-byte Escape handling lets trailing CSI bytes like `\x1b[C` masquerade as destructive single-key shortcuts (`c` for Clear).
- **Slice read buffers (`data := buf[:n]`) for static bounds provability:** Guarding slice indexes with `len(data)` rather than raw `io.Reader` return counts satisfies `gosec` `G602` cleanly without `#nosec` comments.
- **Prefer hand-structured SVG over raster diagrams in active repos:** A small, self-contained `.svg` looks just as polished in a GitHub README while staying text-diffable as the architecture evolves.
