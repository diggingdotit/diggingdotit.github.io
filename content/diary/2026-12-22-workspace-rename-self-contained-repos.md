---
title: "Renaming the Workspace Root & Enforcing Self-Contained Public Repos"
slug: "workspace-self-contained"
date: 2026-12-22T03:45:00Z
draft: false
categories: ["Diary"]
tags: ["gemtop", "workflow", "bash", "antigravity", "open-source"]
summary: "Retiring the legacy ~/VSCODE workspace name in favour of ~/CODE, replacing a hardcoded pre-push hook path with portable PATH resolution, auditing tracked files for zero local-path leaks, and codifying the self-contained invariant in gemtop's specification."
---

Having stopped using Visual Studio Code, keeping every repository under `~/VSCODE` had become a lingering misnomer. Moving a top-level workspace directory to `~/CODE` sounds like a one-line `mv`, yet modern AI-assisted workflows quietly weave absolute paths into agent rules, project JSON files, git hooks, and local binaries. Before renaming anything, we audited the full footprint so nothing would break mid-workflow.

## Auditing Before Moving

Scanning the home directory and all three repositories surfaced only a small, well-defined set of dependencies:

- **Global agent configuration:** `~/.gemini/AGENTS.md`, `~/.gemini/antigravity-cli/settings.json*`, and `~/.gemini/config/projects/*.json` carried trusted workspace paths and allowlisted command rules pointing at `~/VSCODE`.
- **Personal toolkit (`ai_toolkit`):** `AGENTS.md` referenced `~/VSCODE/ai_toolkit/...` and `~/VSCODE/diggingdotit.github.io/AGENTS.md` for global routing, while `~/bin/go-local-audit.sh` turned out to be a stale standalone copy rather than a symlink to `ai_toolkit/tools/go-local-audit.sh`.
- **Public repo leak (`gemtop`):** `scripts/hooks/pre-push` contained a hardcoded `${HOME}/VSCODE/ai_toolkit/tools/go-local-audit.sh` path—harmless on one machine, but a portability bug in a newly public open-source repository.

## Two-Phase Migration & Making `gemtop` Strictly Self-Contained

Because Antigravity protects its own `~/.gemini` configuration files from in-session edits—and anchors the active session to the current workspace directory—we split the migration into two clean phases:

1. **In-repo cleanup first (`ed0852d` & `9981e38`):** Updated `ai_toolkit/AGENTS.md` to `~/CODE/...` and refactored `gemtop/scripts/hooks/pre-push` to resolve `go-local-audit.sh` via `GO_LOCAL_AUDIT_SCRIPT` or `command -v go-local-audit.sh`, falling back cleanly to `go vet ./...` and `go test -race ./...` when the optional wrapper is not installed.
2. **Directory move, timestamped backups & verification:** After exiting the session, we renamed `~/VSCODE` to `~/CODE`, backed up the five Antigravity JSON configs with `cp -p` and an ISO timestamp (`YYYYMMDDTHHMM`) instead of `.bak` suffixes, updated the paths in place, and replaced `~/bin/go-local-audit.sh` with a symlink into `~/CODE/ai_toolkit/tools/`.

A terminal paste hiccup produced a second timestamped backup set two minutes after the first, which turned into a good reminder to verify diffs before reacting: `python3 -m json.tool`, `diff -u` against the original `0329` snapshots, and `cmp -s` against the `0331` copies confirmed all five JSON files had migrated cleanly on the first pass.

## Auditing & Codifying the Self-Contained Invariant

With `~/CODE` live, we ran a full tracked-file audit across `gemtop` (and `digging.it`) for any remaining machine-local paths, usernames, or external workspace dependencies. `gemtop` came back completely clean: only portable runtime home paths (`~/.gemtop.json`, `~/.gemtop-state*.json`, `~/.gemini/...`) resolved via `os.UserHomeDir()`, plus a single unit-test mock path in `usage_poller_test.go`.

To keep it that way, we codified **Self-Contained Repository & Portable Paths** directly into `gemtop`'s living `SPECIFICATION.md` (Sections 1 and 11, commit `e07d065`) and kept the release version at `v0.14.0`—holding `v0.14.1` until the upcoming adversarial code review lands real production Go improvements.

## Takeaways

- **Audit hidden agent and tool state before renaming a workspace root:** Git repos themselves are path-agnostic, but agent settings, trusted workspace lists, and local hooks quietly bake in absolute paths.
- **Public repositories must never assume a maintainer's local layout:** Resolving optional helper scripts via environment override or `PATH` with a standard toolchain fallback keeps developer ergonomics without breaking external contributors.
- **Prefer `cp -p` with ISO timestamps over `.bak` files—and verify state before writing automation:** Checking `diff -u`, `cmp -s`, and JSON validity confirmed the migration had already succeeded and avoided writing an unnecessary one-off script.
- **Hold SemVer bumps for real runtime changes:** CI hardening, hook portability, and living-spec updates belong on `development` without churning release tags until production code changes.
