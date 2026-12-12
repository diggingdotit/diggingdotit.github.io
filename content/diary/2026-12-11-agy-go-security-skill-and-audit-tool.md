---
title: "Antigravity Toolkit Mod: Local Go Security Pipeline & Cross-Platform Audit Skill"
slug: "agy-go-security"
date: 2026-12-11T02:50:00Z
draft: false
categories: ["Diary"]
tags: ["antigravity", "golang", "security", "agents-md", "gemini-4", "workflow"]
summary: "Modularising our Antigravity (agy) setup around a versioned toolkit repository, adding an offline Go security pre-flight script, and wiring per-repo AGENTS.md routing to a cross-platform Go security audit skill."
---

Right after shipping [`gemtop v0.9.0`](/diary/gemtop-v0-9-0/), I turned the Go security and pre-release checks we rely on every session into a permanent local workflow: modularising our Antigravity (`agy`) configuration around a versioned toolkit, adding a native offline Go audit script, and pairing it with a cross-platform security skill backed by **Gemini 4 Carbon**.

## Modularising the Antigravity (`agy`) Setup

Keeping rules, personas, and helper scripts scattered inside an editor or CLI application folder makes them easy to lose and awkward to version. Instead, our modified `agy` setup splits responsibilities across three clean layers without embedding machine-specific details into project history:

1. **Thin global entrypoint:** Antigravity's global `AGENTS.md` stays a single `@[Global Agent Rules](...)` include directive pointing to a dedicated, Git-versioned toolkit repository that holds global rules, domain personas, reusable skills, and local scripts in one place.
2. **Repository-scoped domain routing:** Each project's root `AGENTS.md` declares only its own build invariants alongside a compact **Security Domain Configuration** block—naming its active domain skills, allowed native tools, and automation routing rules—whilst ephemeral session notes stay isolated in an unversioned `CHECKPOINT.md`.
3. **Targeted on-demand skill loading:** Referencing a standalone skill file from a Go repository's `AGENTS.md` (rather than registering every language workflow globally) keeps Hugo and non-Go workspaces clutter-free while guaranteeing that Go sessions load and enforce the security checklist automatically.

## The Native Pre-Flight Tool (`go-local-audit.sh`)

To avoid burning cloud model tokens on defects that deterministic local compilers and static analysers already catch instantaneously, I added `go-local-audit.sh` to the toolkit's `tools/` directory. Running under `set -eu` and resolving binaries directly from `go env GOPATH`, it executes five sequential gates entirely offline:

1. **`go vet ./...`** — standard Go toolchain checks for suspicious constructs and printf/struct-tag mismatches.
2. **`go test -race ./...`** — full package and end-to-end test execution under the Go data-race detector.
3. **`gosec ./...`** — AST-level security scanning for slice bounds, file permissions, path traversal, and credential heuristics (enforced with zero new `#nosec` annotations).
4. **`govulncheck ./...`** — call-graph reachability checks against the Go vulnerability database.
5. **`golangci-lint run`** — aggregated static lint verification across every package.

Testing the pipeline live inside `agy` against `gemtop` (`7` packages, `4,149` lines of Go) also verified Antigravity's workspace sandbox boundary: because `agy` confines shell runs to the active repository with loopback networking disabled by default, invoking an external toolkit script that binds local `httptest` listeners cleanly triggers explicit user approval and streams the terminal buffer back with zero issues and zero cloud source upload.

## The Cross-Platform Security Skill (`go-security.md`)

Static linters excel at syntax and local AST patterns, but they rarely catch cross-OS behavioural drift. Adding `go-security.md` to the toolkit's `skills/` directory bridges that gap with two strict operating rules:

- **Local execution first:** Before declaring any Go code generation, refactor, or pre-push review complete, the agent must run `go-local-audit.sh` and read the local terminal report directly—spending zero extra cloud quota when the build is clean and escalating to **Gemini 4 Carbon** to formulate patches immediately if any vulnerability, lint failure, or data race surfaces.
- **High-reasoning cross-platform audit vectors (macOS & Linux):**
  - **APFS vs `ext4`:** Checking path and filename handling against case-insensitive macOS defaults versus case-sensitive Linux filesystems.
  - **Command sanitisation:** Ensuring any `os/exec` invocation passes explicit argument slices rather than shell-interpolated strings across differing system shells.
  - **Privilege drops:** Verifying that binaries requiring elevated system hooks drop root privileges safely post-initialisation via native `syscall` primitives.

## Full `go-security` Verification & `//nosec` Audit (`gemtop`)

Running the full cross-platform audit against all 7 production Go files in `gemtop` confirmed clean `CGO_ENABLED=0` Linux `amd64`/`arm64` cross-compilation, static `os/exec` argument slicing for `stty`, consistent APFS-vs-`ext4` path and atomic-rename behaviour, and zero blocking vulnerabilities.

Reviewing all 5 existing `#nosec` annotations also surfaced two worthwhile defence-in-depth cleanups, tracked and resolved in [`#18`](https://github.com/diggingdotit/gemtop/issues/18):

- **Bounded config & profile reads (`internal/config/config.go`):** Replaced unbounded `os.ReadFile` calls in `LoadAppConfig` and `LoadCustomProfiles` with a shared `readBoundedConfigFile` helper (`os.Stat` regular-file check, read-only `os.DirFS`, and a `1 MB` `io.LimitReader` cap), matching `stats.LoadDiskState` and removing 2 `#nosec G304` annotations (dropping `gosec`'s total `Nosec` count from `5` to `3` with `0` issues across `4,187` lines).
- **Regular-file guard in the Antigravity watcher (`internal/antigravity/watcher.go`):** Tightened `discoverFiles()` from `!info.IsDir()` to `info.Mode().IsRegular()` (verified with a `syscall.Mkfifo` unit test) so a stray FIFO or device node matching the transcript glob cannot block polling.

## Post-`v0.9.0` Backlog Triage (`gemtop`)

Alongside [`#18`](https://github.com/diggingdotit/gemtop/issues/18), I logged two ergonomics and TUI design issues for the next `gemtop` cycle:

- **Shorter CLI flag aliases ([`#16`](https://github.com/diggingdotit/gemtop/issues/16)):** Adding concise shorthand flags such as `-wa` / `--wa` for `-watch-antigravity` (taking advantage of Go's stdlib `flag` package supporting both single- and double-dash forms automatically) and reviewing other long options (`-auto-port`, `-reset-state`, `-no-color`, `-port`, `-profile`, `-config`).
- **Separate Antigravity & AI Studio TUI sub-windows ([`#17`](https://github.com/diggingdotit/gemtop/issues/17)):** Evaluating whether passively watched Antigravity transcript metrics and live loopback gateway AI Studio API quotas should be split into distinct panels while keeping the 76-column layout and `<=24`-line compact budget intact.

## Takeaways

- **Keep global `agy` config as a one-line pointer:** Referencing a dedicated toolkit repository via `@[...]` keeps global rules, skills, and scripts versioned together without duplicating files inside application directories.
- **Run deterministic gates locally before spending reasoning tokens:** Bundling `go vet`, `go test -race`, `gosec`, `govulncheck`, and `golangci-lint` into one `set -eu` pre-flight script catches races and SAST issues offline in seconds.
- **Route domain skills per repository:** Declaring active skills and allowed native tools in a project's `AGENTS.md` enforces mandatory pre-finish audits on Go codebases without polluting unrelated repositories.
- **Audit every `//nosec` line, not just failing findings:** Reviewing suppressed `gosec` annotations directly turned up unbounded config reads and a FIFO edge case—cutting `gemtop`'s `Nosec` count from `5` to `3` while hardening both macOS and Linux behaviour.
