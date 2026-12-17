---
title: "gemtop v0.12.1: Zero-Quota 429s, Split macOS CI & Constrained Race Guardrails"
slug: "gemtop-v0-12-1"
date: 2026-12-17T16:04:00Z
draft: false
categories: ["Diary"]
tags: ["gemtop", "golang", "ci", "github-actions", "testing", "release"]
summary: "Shipping gemtop v0.12.1 with accurate HTTP 429 limit: 0 handling, splitting slow macOS runners out of development CI, and enforcing GOMAXPROCS=2 race stress tests via a shellcheck-clean pre-push hook."
---

Following [`v0.12.0`](https://github.com/diggingdotit/gemtop/releases/tag/v0.12.0), a real-world edge case and a recurring GitHub Actions bottleneck pushed [`gemtop`](https://github.com/diggingdotit/gemtop) through a crisp [`v0.12.1`](https://github.com/diggingdotit/gemtop/releases/tag/v0.12.1) patch release and a much tighter local-to-CI verification loop.

## Separating Zero-Quota `429`s from Real Throttling (`v0.12.1`)

Calling a Gemini model that is unavailable on the current billing tier returns `HTTP 429 RESOURCE_EXHAUSTED` with `"limit: 0"` in the payload. Previously, `gemtop` treated every `429` identically—triggering the `🛑 THROTTLED` banner and keeping the model visible even though no rate limit had actually been exceeded.

- **Proxy & stats classification (`8d26610`):** Added `IsZeroQuota429` in `internal/proxy` and `isZeroQuotaClientErr` in `internal/stats` so `429` responses carrying `limit: 0` emit `"429 No Access (limit: 0 on current tier)"` into `Total4xx` / `LastClientError` instead of `Total429` / `Last429Time`, and exclude the inaccessible model from active views.
- **Patch release (`v0.12.1`):** Unified `0.12.1` across config, tests, `README.md`, and `SPECIFICATION.md`, verified all checks locally, fast-forwarded `main`, and published signed binaries for macOS and Linux.

## Splitting `macos-latest` Out of `development` CI

GitHub's hosted `macos-latest` runner pool frequently queued for 10–15+ minutes during busy hours—and because `ubuntu-latest` and `macos-latest` shared a single workflow matrix, a macOS runner queue timeout would fail or cancel the whole `CI` status check even when Linux passed in 90 seconds.

- **Independent workflows (`ci.yml` & `ci-macos.yml`):** Split macOS into its own `.github/workflows/ci-macos.yml` workflow (`push: [main]`, `pull_request: [main, development]`, `workflow_dispatch:`) while `.github/workflows/ci.yml` runs `ubuntu-latest` tests plus `GOOS=darwin` (`arm64` and `amd64`) cross-compilation checks on every push.
- **Why not rely solely on fast local Apple Silicon runs?** Earlier (`b47c74e`), GitHub's slower macOS VMs caught a startup `SIGINT` race that fast local runs missed. Keeping `ci-macos.yml` on `main` and PRs preserves clean VM checks while `development` stays fast (~90s).

## Deterministic Local Race Stress & `pre-push` Guardrails

To reproduce slow-VM goroutine scheduling locally before pushing—and without relying on agent memory alone—we hardened both layers:

- **Constrained `-race` stress in `go-local-audit.sh`:** Updated `tools/go-local-audit.sh` in `ai_toolkit` to run `GOMAXPROCS=2 go test -race -count=3 ./...` (~24s uncached) alongside `go vet`, `gosec`, `govulncheck`, and `golangci-lint`.
- **Versioned `pre-push` hook (`scripts/hooks/pre-push`):** Added a Google Shell Style Guide compliant, `shellcheck`-clean `pre-push` hook activated via `git config core.hooksPath scripts/hooks`. Pushes touching `.go` or `go.mod` automatically enforce `gofmt` and `go-local-audit.sh`, while docs-only or workflow-only pushes skip cleanly.

## Takeaways

- **Not every `HTTP 429` means rate-limiting:** Inspecting `"limit: 0"` prevents tier-locked models from falsely triggering `🛑 THROTTLED` alerts.
- **Decouple slow runner pools from fast feedback loops:** Keeping `ubuntu-latest` + `GOOS=darwin` cross-builds on `development` and `macos-latest` on `main` / PRs eliminates 15-minute queue bottlenecks without losing release coverage.
- **Simulate slow CI locally with `GOMAXPROCS=2 -count=3`:** Throttling parallelism exposes timing and startup races in ~24 seconds on Apple Silicon.
- **Use Git hooks for deterministic enforcement:** Agent rules are helpful, but a `shellcheck`-verified `scripts/hooks/pre-push` hook guarantees checks run on every Go push.
