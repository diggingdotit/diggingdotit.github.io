---
title: "Automated Gemini Catalogue Drift CI & Our Second Same-Day CalVer Release"
slug: "catalog-drift-ci"
date: 2026-12-24T04:06:00Z
draft: false
categories: ["Diary"]
tags: ["gemtop", "ci", "go", "calver", "gemini", "github-actions"]
summary: "Updating gemtop's embedded Gemini model catalogue and pricing against live Google docs (#31), eliminating manual catalogue chasing with a daily GitHub Actions drift check, and cutting our second same-day CalVer release (v1.20261224.2)."
---

Right after shipping `gemtop v1.20261224.1`, a follow-up check against Google's live Gemini Developer API documentation highlighted why static embedded model catalogues inevitably drift: `gemini-helium` had launched GA six days earlier, `gemini-3.8-flash` and `gemini-2.5-flash-lite` were still active (yet falsely flagged `[DEP]` because our baseline only listed `gemini-4-*`), and paid-only models (`gemini-4-carbon`, `gemini-4-neon`) were still listed under the `free` profile.

## Triage First, Then Fix the Catalogue (`#31`)

Before opening issues, we triaged the follow-up list against `main` (`v1.20261224.1`) so we would not pollute the public issue tracker with bugs already resolved or scope creep outside `gemtop`'s pure Gemini / Google AI Studio / Antigravity focus (dropping third-party OpenAI compatibility suggestions). That left six clean issues (`#31`–`#36`), plus a later `[P3][Distribution]` issue (`#37`) for `go install ...@latest` and an optional Homebrew tap.

We tackled `#31` directly against Google's live `models.md.txt`, `pricing.md.txt`, and `deprecations.md.txt`:

- **Embedded defaults & pricing:** Added `gemini-helium`, `gemini-3.8-flash`, `gemini-3.6-flash`, `gemini-3.5-flash-lite`, `gemini-2.5-flash-lite`, and active preview pricing to `DefaultConfigJSON`, and removed paid-only `gemini-4-carbon` and `gemini-4-neon` from the `free` profile so `free` is a strict subset of `paid`.
- **Precision deprecation rules:** Added `ExcludePrefixes` to `DeprecatedModelInfo` so prefix-matched deprecated models (`gemini-2.5-flash` ➔ `gemini-3.5-flash-lite`, `gemini-3.5-flash` ➔ `gemini-3.6-flash`) match their snapshot suffixes without falsely matching active `-lite` or `-image` siblings, alongside `gemini-2.5-pro` ➔ `gemini-3.8-flash` and sub-minor exemptions for active `3.x` previews.
- **HTML schedule table parsing:** Extended `ParseDeprecatedModelsFromDoc` to parse HTML `<table>` lifecycle rows in `deprecations.md.txt` alongside prose notices and Markdown pipe tables.

## Stopping Manual Drift Chasing with Daily CI (`catalog-drift.yml`)

Keeping `gemtop` strictly passive and zero-phone-home at runtime is a core security invariant—so runtime auto-fetching was off the table. Instead, we moved freshness detection into CI via a new daily scheduled workflow (`.github/workflows/catalog-drift.yml`, running at `07:00 UTC` with `permissions: contents: read, issues: write`):

- **New GA model detection:** Parses `## All Gemini <N> models` (`N >= 3`) tables in `models.md.txt` (filtering out `-live`, `-tts`, `-image`, `-transcribe`, `-preview`, and `-exp` variants) and flags any active GA text model missing from `DefaultConfigJSON`.
- **Date-aware pricing & Free Tier checks:** Parses each model's `Standard` pricing table in `pricing.md.txt`, evaluating scheduled transitions like `"$0.75 through December 31, 2026. $1.50 starting January 1, 2027."` against the current date—so on 1 January 2027, the check will automatically detect the price step-up without anyone setting a calendar reminder.
- **Deduplicated issue reporting:** On failure, the workflow opens (or appends a comment to) a single open `[Drift] Gemini model catalog / pricing update detected` issue rather than spamming duplicates.

Push/PR CI (`ci.yml`) stays focused on the deprecation gate so a surprise Google launch mid-week never blocks an unrelated bugfix PR.

## Second Same-Day Release: `v1.20261224.2`

Because `#31` updated end-user runtime pricing and deprecation behaviour, we cut and signed **`v1.20261224.2`** straight away. Switching to Go-safe CalVer (`v1.YYYYMMDD.N`) made a second same-day release completely frictionless: `go-local-audit.sh` passed 9/9 packages (`-race -count=3`, `0` `gosec`, `0` `govulncheck`, `0` `golangci-lint`), `main` fast-forwarded cleanly to `3dd7803`, and `release.yml` kicked off cross-platform builds and SLSA provenance attestations automatically.

## Pruning Orphaned Pre-Public Tags

We also cleaned up 15 legacy Git tags (`v0.8.2`–`v0.13.1`, 13 of which still lived on `origin`) left behind when pre-public GitHub Releases were deleted before `gemtop` went public at `v0.14.0`. After pruning, local tags, `origin`, and GitHub Releases have exact 3-tag parity (`v0.14.0`, `v1.20261224.1`, `v1.20261224.2`). Rather than adding a weekly GitHub Actions cron job (which would add maintenance and `contents: write` blast radius for a one-time historical artefact), we opted for the simpler habit of `gh release delete <tag> --cleanup-tag` whenever retiring a future release.

## Takeaways

- **Never file audit output blindly:** Triaging against `main` and our pure-Gemini scope kept the public issue tracker clean and prevented duplicate or off-mission issues.
- **Prefix deprecation rules need explicit sibling exclusions:** Matching `gemini-2.5-flash-*` without excluding `gemini-2.5-flash-lite` silently breaks active sibling tiers; `ExcludePrefixes` makes the rule exact.
- **Push freshness checks into scheduled CI, not runtime code:** A 15-second daily GitHub Actions job against `ai.google.dev/*.md.txt` catches new GA models, date-based price flips, and deprecations within 24 hours whilst preserving `gemtop`'s zero-phone-home security boundary.
- **CalVer removes release hesitation:** Cutting `v1.20261224.2` minutes after `v1.20261224.1` had zero version-numbering bike-shedding and kept users' embedded defaults current immediately.
- **Know when *not* to automate:** Daily CI made sense for external Google model drift; for one-off orphaned tags, `gh release delete <tag> --cleanup-tag` beats another cron workflow.
