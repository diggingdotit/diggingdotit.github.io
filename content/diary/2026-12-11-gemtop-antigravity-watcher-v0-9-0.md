---
title: "gemtop v0.9.0: Passive Antigravity Watcher, Version-Agnostic Quotas & Pre-Release Audit"
slug: "gemtop-v0-9-0"
date: 2026-12-11T00:50:00Z
draft: false
categories: ["Diary"]
tags: ["gemtop", "golang", "antigravity", "clean-architecture", "security", "tui"]
summary: "Shipping gemtop v0.8.7 and v0.9.0: generation-agnostic Gemini 5+ model handling, a living SPECIFICATION.md, passive read-only Antigravity JSONL transcript tracking, and a four-pillar Go production audit."
---

Two cohesive releases took `gemtop` from `v0.8.6` through `v0.8.7` to `v0.9.0`—first making model lifecycle and quota resolution painless across past, deprecated, and future `Gemini 5+` generations (`#12`) while slimming `SPECIFICATION.md` back to a true living specification (`#13`), and then landing the passive Antigravity transcript watcher (`#5`) after a Clean Architecture and four-pillar Go audit.

## Generation-Agnostic Model Lifecycle (`v0.8.7`)

Hardcoding a single major generation (`< v4`) breaks down as soon as same-generation models retire (`gemini-4-argon` auto-routing to `gemini-4-carbon`), unversioned aliases linger (`gemini-pro`), or next-generation previews (`gemini-5-*`) arrive alongside active models.

To close Issue `#12` cleanly:

- Added `config.NormalizeModelID`, `(major, minor)` `config.ParseGeminiVersion`, and `config.KnownDeprecatedModels` with replacement quota mapping and longest hyphen-prefix fallback in `GetLimitsForModel`—so suffixed variants such as `gemini-4-carbon-medium` inherit `gemini-4-carbon`'s limits automatically, while unlisted `gemini-5-*` models inherit safe tier defaults without partial `-override` flags zeroing `TPM` or `RPD`.
- Extended `stats.UsageMetadata` with `ThoughtsTokenCount` and `ToolUsePromptTokenCount`, fixed the context-caching hit-rate denominator (`cached / prompt`, since Gemini's `promptTokenCount` already includes cached tokens), and surfaced zero-config deprecation warnings on live proxied traffic within the strict `76x24` TUI budget.
- Replaced the shell `awk` deprecation check in CI with a Go test (`GEMTOP_VERIFY_LIVE_DOCS=1`) backed by hermetic parser fixtures, and stripped 160 lines of accumulated per-release changelogs out of `SPECIFICATION.md` so it stays strictly an architecture and contract specification.

## Passive Antigravity Transcript Tracking (`v0.9.0`)

Before writing `internal/antigravity` for Issue `#5`, inspecting both the Go package dependency graph and a live Antigravity `transcript.jsonl` uncovered two details that saved subtle bugs:

1. **Additive input tokens:** Unlike Gemini REST `usageMetadata` (where `promptTokenCount` includes cached tokens), Antigravity's `PLANNER_RESPONSE` and `CHECKPOINT` lines record uncached `input_tokens` separately from `cache_read_tokens`. Mapping `PromptTokenCount = input_tokens + cache_read_tokens` keeps total spend and cache hit rates consistent across both ingestion paths.
2. **Clean Architecture inbound adapter:** Keeping JSONL parsing pure and opening files strictly read-only via `os.DirFS` (`256 KB` bounded line reader, max 64 active transcripts, seek-to-EOF on startup with a trailing `64 KB` scan to seed `lastModel` for immediate `/compact` `CHECKPOINT` events) let `internal/antigravity` plug into `GatewayState.RecordCompletion` with zero `#nosec` suppressions and zero prompt or path retention.

## Four-Pillar Go Production Audit

Running a line-by-line review across Security & Robustness, Clean Code, KISS, and Documentation Alignment before tagging `v0.9.0` caught four worthwhile fixes:

- **Top-level `"api_key"` fallback & shutdown drain order:** `GetProfileAPIKey` now falls back to `appConfig.APIKey` when a profile omits its own key, malformed `~/.gemtop.json` files return an explicit parse error instead of failing silently, and `server.Shutdown` drains in-flight streams *before* `SaveDiskState` flushes final counters.
- **Trimming test-only code from the binary:** Moving `ParseDeprecatedModelsFromDoc` and its compiled regexes into `doc_parser_test.go` and precomputing the embedded deprecation baseline once in `init()` shrank `internal/config` and removed per-frame map allocations.
- **Unmasking a 10-minute `RLock` + `t.Fatalf` test deadlock:** When an undrained `countTokens` response body in `TestE2EProxyPipeline` raced ahead of the proxy handler on `ubuntu-latest`, calling `t.Fatalf` (`runtime.Goexit()`) before `state.RUnlock()` leaked the read lock and hung `httptest.Server.Close()` for the full 10-minute Go timeout. Draining the body, awaiting completion, and never calling `t.Fatalf` while holding a lock eliminated the flake completely.

## Takeaways

- **Keep specifications living and changelogs separate:** Restricting `SPECIFICATION.md` to current architecture and contracts eliminates ~30% historical bloat that already belongs in GitHub Releases, tags, and the developer diary.
- **Inspect real wire/log schemas before coding:** Verifying live `transcript.jsonl` tuples caught that `input_tokens` and `cache_read_tokens` are additive rather than inclusive, preventing skewed prompt totals and `>100%` cache ratios.
- **`os.DirFS` is a clean read-only boundary in Go stdlib:** Opening watched files via `os.DirFS(dir).Open(base)` enforces read-only, traversal-safe access in Go 1.22+ while passing `gosec` cleanly without `#nosec`.
- **Never call `t.Fatalf` while holding a mutex:** `t.Fatalf` terminates the test goroutine via `runtime.Goexit()`; without `defer mu.RUnlock()` or unlocking first, any background server shutdown waiting on `mu.Lock()` deadlocks until the test runner times out.
