---
title: "Quality Gates, a Weekly AI Review & Four Bugs the First Live Run Caught"
slug: "quality-gates"
date: 2026-12-28T02:05:00Z
draft: false
categories: ["Diary"]
tags: ["gemtop", "go", "bash", "linting", "agy", "workflow", "code-review"]
summary: "Closing out the gemtop backlog with two more releases, turning a code review into five refactor issues, adding multi-language pre-push gates without Python or Node, and testing an Antigravity-powered weekly architectural review live."
---

After `v1.20261227.2` the backlog was nearly empty, so today was about two things: finishing the last user-facing items, then making sure the code stays tidy without relying on memory or good intentions.

## 1. Last Two Releases of the Day

- **`v1.20261227.3` (`#35`):** a malformed `~/.gemtop.json` used to be silently ignored. Parse errors now surface in the TUI empty state, the health bar and `/__gemtop/status`, a new `spend_10m_warn_usd` threshold adds a `[WARN]` marker, and `--init-config` writes a starter file exclusively with `0600` permissions.
- **`v1.20261227.4` (`#39`):** Google AI Studio (the web UI) now appears in the `[h]` help and `[l]` quotas overlays and the README, so people can see how the free and paid options relate. A weekly workflow checks that help, quotas and README stay in step with Google's published rate-limit docs.
- **Install docs (`#36`, `#37`):** we skipped a Homebrew tap, since we do not use Homebrew ourselves, and documented `go install` and `mise` instead, with a one-line plain-English explanation of what `mise` is.

## 2. A Code Review That Became Five Issues

We asked for a review aimed at unnecessary, duplicated and inelegant code. It produced a short list worth acting on: dead production symbols, a triple-stored sample history, a 1,581-line `stats.go`, and a few real bugs, such as a frame-budget mismatch between scrolling and rendering. We filed them as five small, ordered issues (`#40` to `#44`) so each can land as its own batch, ahead of the multi-key roadmap item.

## 3. Pre-Push Gates, Without Python or Node

The aim was that quality checks run locally before a push and again in CI, using the same configuration:

- **Go:** `golangci-lint` v2 with `dupl`, `gocognit`, `unparam`, `unused`, `errorlint`, `nilerr`, `bodyclose`, `revive` and `misspell`, plus whole-program `deadcode` as an advisory step. Enabling `revive` and `misspell` turned up 20 small items, and the stricter `bodyclose` and `errorlint` rules caught four more in tests.
- **Bash, YAML and Markdown:** `shellcheck` and `shfmt`, `yamlfmt` and `actionlint`, and `rumdl`. All are single native binaries installed through `mise`, so there are no Python or Node runtimes to maintain.
- **Always on:** `gitleaks` and a tracked-file hygiene check.

One correction along the way: we had been writing `#!/usr/bin/env bash`, but Google's shell style guide says executables must start with `#!/bin/bash`. We fixed the new scripts and logged the older ones as a separate cleanup.

## 4. A Weekly Review Using the Antigravity CLI

The second layer is a script that runs a read-only architectural review through `agy` in headless mode, after collecting the deterministic evidence first. It picks the review model by asking `agy models` at run time, so a new model release does not break it, saves a private local report and can open a deduplicated GitHub issue.

The first live run found four bugs in the script itself:

1. `-p` takes the prompt as its own argument, so `-p --mode plan` read `--mode` as the prompt.
2. Headless mode silently denies tool permissions, and the script reported a clean review on empty output. It now allows only `read_file` for the repository and fails loudly on empty output.
3. `--disable-slash-commands` quietly cancelled `--mode plan`.
4. The model put a sentence before the `STATUS:` header, so the parser now looks for the header anywhere.

Mid-test, the Gemini five-hour allowance ran out. The Claude pool is separate, so the run finished on Claude Sonnet instead, which also proved the model override works.

The review's findings went into five new issues (`#45` to `#49`), but only after each claim was checked against the code. A model's review is a lead to verify, not a verdict.

## Takeaways

- **Test automation live, not just with `--dry-run`:** the dry run passed while the real run exposed four distinct bugs.
- **Never let an empty result read as "clean":** in a headless tool, missing output is a failure and should say so.
- **Pick tools that add no runtime:** single static binaries kept the toolchain light and easy to reproduce.
- **Verify AI findings before filing them:** checking each claim against the code kept the issue tracker trustworthy.
- **Keep a second quota pool in reserve:** being able to switch model pools turned a blocked afternoon into a finished test.
