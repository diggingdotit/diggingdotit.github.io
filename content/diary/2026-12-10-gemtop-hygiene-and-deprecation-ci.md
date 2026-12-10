---
title: "gemtop: Repo Hygiene, gosec G101 & Key-Free Deprecation CI"
slug: "gemtop-deprecation-ci"
date: 2026-12-10T04:30:00Z
draft: false
categories: ["Diary"]
tags: ["gemtop", "golang", "ci", "security", "gosec", "gemini-4"]
summary: "Auditing gemtop against repository invariants, resolving a subtle gosec G101 false positive without #nosec, removing deprecated gemini-4-argon, and adding a key-free live deprecation check to GitHub Actions."
---

Before bumping `gemtop` past `v0.8.6`, I spent a focused maintenance session auditing the repository against its standing invariants, cleaning up test fixtures, and automating model-deprecation checks in CI.

## Repository Audit & Centralised URLs

Walking through `AGENTS.md` alongside the codebase surfaced three small hygiene gaps:

- External portal URLs were duplicated inline across `internal/tui/tui.go`.
- Several test fixtures in `internal/proxy/proxy_test.go` and `internal/config/config_test.go` still used realistic `AIza...` prefixes rather than clearly synthetic placeholders.
- `.gitignore` blocked `node_modules/` and `build/`, but not `public/`.

Centralising the external URLs into exported constants in `internal/config/config.go` immediately triggered a `gosec` **G101** failure in Security CI: naming a constant `URLAIStudioAPIKey` and assigning it a string literal tripped `gosec`'s credential-name heuristic, even though the value was a public URL. Rather than adding a `#nosec` suppression, renaming the constant to `URLAIStudioPortal` eliminated the false positive cleanly.

## Catching Deprecated Models Without an API Key

Noticing that `gemini-4-argon` is deprecated (with a December 15, 2026 shutdown notice), I removed it from `DefaultConfigJSON`, test fixtures, and `SPECIFICATION.md`, then added `TestDefaultConfigNoDeprecatedModels` as an offline unit gate.

A static blocklist alone only catches models after you already know they are deprecated. While `generativelanguage.googleapis.com/v1beta/models` returns `403` without an API key, Google's public Markdown documentation mirror at `ai.google.dev/gemini-api/docs/deprecations.md.txt` returns `200` with no authentication and lists each model's release date, shutdown date, and replacement table.

Wiring a lightweight `curl` + `awk` step into `.github/workflows/ci.yml` now verifies every model ID in `DefaultConfigJSON` against the live deprecations table—flagging any model with a deprecation callout or a shutdown date other than `No shutdown date announced`.

## Looking Ahead to Next-Generation Models

Checking whether `gemtop` is already version-agnostic confirmed that the runtime proxy, stats pipeline, `ExtractGeminiMajorVersion`, and `GetLimitsForModel` fallbacks handle `gemini-5-*` dynamically, and updating `TestDefaultConfigNoDeprecatedModels` to compute `maxMajor` dynamically removed the hardcoded `< 4` check there. Remaining `gemini-4-*` assumptions and `gemini-5-*` unit tests are now tracked in **Issue #12** for the next session.

## Takeaways

- **Test future major versions explicitly:** Dynamic runtime parsing is only half the story—drift detectors, fallback limits, and path resolvers should also have explicit `gemini-5-*` test cases.
- **Identifier names matter to SAST:** `gosec` `G101` inspects variable and constant names for substrings like `APIKey`; naming URL constants `URL...Portal` avoids false positives without `#nosec`.
- **Public docs mirrors beat API keys in CI:** Parsing `deprecations.md.txt` gives CI a zero-secret, live check for deprecated default models while keeping `go test ./...` fast and offline.
