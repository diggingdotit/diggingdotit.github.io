---
title: "Clean-Room Audit, Go-Safe CalVer & First SLSA Attestation for gemtop"
slug: "clean-room-calver"
date: 2026-12-24T02:35:00Z
draft: false
categories: ["Diary"]
tags: ["gemtop", "security", "go", "calver", "slsa", "antigravity", "bash"]
summary: "Running a clean-room AI Studio adversarial audit across all 27 production Go files in gemtop, fixing all 10 verified findings, adopting Go-safe CalVer (v1.20261224.1), verifying our first SLSA v1 Build Provenance Attestation, and adding a Shell & Bash Scripting guardrail to ai_toolkit."
---

With `gemtop` now public at `v0.14.0` and all 27 production Go files sitting at ~7.5k LOC—well inside full-codebase review range—we ran a **clean-room adversarial audit** before cutting our next release. Rather than auditing inside the same coding context that wrote the code, we bundled all 27 production Go files, `go.mod`, docs, `docs/architecture.svg`, and all six GitHub Actions workflows with line numbers and fed them cold into Google AI Studio.

## Clean-Room Audit: 10 Verified Findings, Zero Hallucinations

Every single one of the 10 ranked findings AI Studio returned checked out directly against the source tree—including two High-severity invariant bugs that local unit tests had missed:

- **State persistence contamination (`[F-01]`):** `StateStore.Save` serialised the combined `state.Models` map, causing Antigravity transcript usage to restore into `ProxyModels` (`AI STUDIO API`) on restart. Scoped persistence strictly to `state.ProxyModels` (with a legacy fallback only when Antigravity state is empty).
- **Broken TUI table scroll bounds (`[F-02]`):** Keyboard scrolling clamped against combined `ModelCount()` and a hardcoded `ActiveModelsPageSize(h)`, which could block scrolling altogether or over-scroll an active section. Added `ResolveSectionScrollBounds` so `[↑/↓]` and `[j/k]` track each section's real item count and dynamic layout budget.
- **24-row overlay & WCAG badge precision (`[F-03]`, `[F-10]`):** Removed a trailing newline on line 24 of `RenderHelpOverlay` and `RenderQuotaOverlay` that pushed line 1 off-screen on 80×24 terminals, and capped AI Studio numeric cells (`999+`, compact `RPD` formatting) so trailing `[OK]`/`[WARN]`/`[CRIT]` WCAG badges can never clip at 76 columns.
- **Subprocess, transcript & FIFO hardening (`[F-04]`, `[F-05]`, `[F-09]`):** Added `cmd.WaitDelay = 500ms` to the `agy usage` subprocess so grandchild pipe holders cannot hang shutdown, retained bounded `knownOffsets` (up to 1,024 paths) so resuming a conversation outside the top-64 `modTime` window never replays historical turns from offset `0`, and added `syscall.O_NONBLOCK` (plus `syscall.O_NOFOLLOW` in `usage_log.go`) to block racing FIFO opens immediately.
- **Proxy headers & clean shutdown (`[F-06]`, `[F-07]`, `[F-08]`):** Rejected multi-`Origin` header smuggling and enforced case-insensitive `Sec-Fetch-Site` checks consistently across `handler.go` and `proxy.go`; fixed an unreachable second-signal force-exit branch in `main.go` with a dedicated `shutdownDone` channel; restored the terminal before printing the shutdown banner and forced `server.Close()` on shutdown timeout.

We paired every fix with a targeted regression test and ran `go-local-audit.sh`: all 9 packages passed `-race -count=3` with `0` `gosec` issues, `0` `govulncheck` findings, and `0` `golangci-lint` issues. We also synced `SPECIFICATION.md` and `README.md` (removing the stale private-repo note and documenting `gh attestation verify`), and pinned `golangci-lint` to `v2.16.0` in `ci.yml` whilst deliberately keeping `setup-go` on `'stable'` so release binaries inherit Go stdlib security patches automatically.

## Switching to Go-Safe CalVer (`v1.20261224.1`)

In the age of fast-moving AI tooling, `v0.14.1` hides how fresh a CLI's embedded model catalogue and pricing table really are. Switching to DateVer/CalVer gives users an immediate freshness signal—yet pure `v2026.12.24` breaks Go's Semantic Import Versioning (`MAJOR >= 2` requires a `/v2026` module suffix in `go.mod`).

The clean Go-native solution is **`v1.YYYYMMDD.N`** (1-indexed daily sequence):

- **100% valid Go SemVer** with zero `/vN` module-path suffix (`v0` and `v1` both omit `/vN`).
- **Graduates out of `v0.x`**, sorts cleanly above `v0.14.0`, and handles same-day hotfixes (`.1`, `.2`, `.3`).
- Leaves `v2` available if a breaking architectural rewrite is ever needed.

## First Verified SLSA v1 Build Provenance Attestation

Tagging and pushing signed **`v1.20261224.1`** triggered all 9 GitHub Actions workflows green and published our first SLSA v1 Build Provenance Attestations alongside the four macOS/Linux binaries and `checksums.txt`. Running `gh attestation verify gemtop-darwin-arm64 --repo diggingdotit/gemtop` initially hit `connect: bad file descriptor` (`EBADF`) on macOS—which turned out to be Little Snitch blocking `gh` from fetching the Sigstore bundle from `tmaproduction.blob.core.windows.net:443`. Once allowed, cryptographic verification passed cleanly against `.github/workflows/release.yml@refs/tags/v1.20261224.1`.

## Workflow Refinement: Short `shellcheck`-Clean Bash Scripts

Copying long wrapped one-liners out of a TUI into macOS Terminal.app repeatedly dropped spaces or injected hard newlines. We used `/learn` to codify a new **Shell & Bash Scripting** rule in `ai_toolkit/AGENTS.md`: write short Bash scripts validated with `bash -n` and `shellcheck` instead of long one-liners, and follow the Google Shell Style Guide for any script longer than 20 lines.

## Takeaways

- **Clean-room audits catch blind spots that in-context reviews miss:** Bundling all 27 production files into a fresh AI Studio session surfaced 10 real, evidence-backed bugs—including cross-restart state contamination and blocked TUI scrolling—with zero false positives.
- **`v1.YYYYMMDD.N` gives Go CLIs DateVer freshness without breaking SemVer:** Staying on `v1` avoids Go's `/vN` module suffix requirement whilst immediately telling users how current the release is.
- **Verify SLSA attestations end-to-end, not just in CI logs:** Running `gh attestation verify` locally validated both the release workflow and our `README.md` instructions—and exposed a real macOS firewall quirk (`tmaproduction.blob.core.windows.net`).
- **Short `shellcheck`-verified scripts beat copy-pasted one-liners:** Persisting that constraint as a global rule eliminates terminal wrap-mangling across every future session.
