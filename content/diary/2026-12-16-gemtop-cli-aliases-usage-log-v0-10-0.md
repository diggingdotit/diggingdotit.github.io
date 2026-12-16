---
title: "gemtop v0.9.1 & v0.10.0: POSIX CLI Aliases, Confined JSONL Usage Logging & Go 1.26 Hardening"
slug: "gemtop-v0-10-0"
date: 2026-12-16T01:50:00Z
draft: false
categories: ["Diary"]
tags: ["gemtop", "golang", "cli", "security", "architecture", "release"]
summary: "Shipping gemtop v0.9.1 and v0.10.0 back-to-back: collision-free single-letter POSIX/GNU CLI aliases across all 16 flags, os.OpenRoot-confined 0600 JSONL usage telemetry (-u / --usage-log), Go 1.26+ security hardening, and a 5-step Clean Architecture refactoring queue."
---

Today I shipped two back-to-back releases of [`gemtop`](https://github.com/diggingdotit/gemtop)—[`v0.9.1`](https://github.com/diggingdotit/gemtop/releases/tag/v0.9.1) and [`v0.10.0`](https://github.com/diggingdotit/gemtop/releases/tag/v0.10.0)—pairing collision-free single-letter CLI aliases ([`#16`](https://github.com/diggingdotit/gemtop/issues/16)) and bounded file-read guards ([`#18`](https://github.com/diggingdotit/gemtop/issues/18)) with an append-only `0600` JSONL usage telemetry logger ([`#15`](https://github.com/diggingdotit/gemtop/issues/15)), a `Go 1.26+` toolchain security floor, and a structured Clean Architecture review ([`#19`](https://github.com/diggingdotit/gemtop/issues/19)–[`#23`](https://github.com/diggingdotit/gemtop/issues/23)).

## Designing Collision-Free Single-Letter CLI Aliases (`v0.9.1`, `#16` & `#18`)

Typing `./gemtop -watch-antigravity -port 8081 -profile free` every session quickly gets tedious. My first instinct was two-letter mnemonics (`-wa`, `-ap`, `-rs`), until stepping back during planning and realising two-letter flags sit awkwardly between POSIX single-letter shorthands (`-w`) and full GNU word options (`--watch-antigravity`).

Instead, we mapped every flag onto a collision-free single-letter alias using 100% Go stdlib `flag` primitives (keeping `go.mod` strictly zero-dependency):

- **Shared-variable `flag.*Var` bindings:** Each canonical flag (`--watch-antigravity`, `--port`, `--profile`, etc.) and its single-letter shorthand (`-w`, `-p`, `-P`, etc.) bind to the exact same field inside a `cliFlags` struct via `registerFlags(fs, &opts)`. Both single-dash (`-flag`) and double-dash (`--flag`) forms work interchangeably with standard last-flag-wins precedence.
- **Intentional casing & reserved `-u`:** Common options stay lowercase (`-a`, `-c`, `-f`, `-h`, `-l`, `-n`, `-o`, `-p`, `-r`, `-s`, `-t`, `-u`, `-v`, `-w`), reserving uppercase strictly for the two genuine first-letter pairs (`-p`/`-P` for `--port`/`--profile` and `-t`/`-T` for `--target`/`--timeout`).
- **Skipping `-?` for shell ergonomics:** Although `-?` mirrors `gemtop`'s TUI `[h/?]` keybinding, `?` is a single-character glob wildcard in `zsh` (macOS's default shell), causing unquoted `./gemtop -?` to fail with `no matches found`.
- **Grouped `-h` / `--help` exiting `0` & bounded reads (`#18`):** Replaced Go's flat alphabetical `flag.PrintDefaults()` dump with a grouped `printUsage(w io.Writer)` exiting `0`, whilst bounding config/profile reads to `1 MB` via `os.DirFS` + `io.LimitReader` and enforcing `info.Mode().IsRegular()` in the Antigravity transcript watcher.

## Confined `0600` JSONL Usage Telemetry & Go 1.26+ Hardening (`v0.10.0`, `#15`)

With `-u` reserved, `v0.10.0` delivered [`#15`](https://github.com/diggingdotit/gemtop/issues/15) (`-u` / `--usage-log` and `"usage_log"` in `~/.gemtop.json`) for offline token analysis across both proxied Gemini API requests and passively watched Antigravity sessions:

- **Strict data minimisation:** `stats.UsageLogger` appends compact UTC JSONL records containing only `ts`, `source` (`proxy` or `antigravity`), sanitised `profile` and `model` IDs, `status_code`, and numeric token counters (`prompt_tokens`, `output_tokens`, `thoughts_tokens`, `tool_use_prompt_tokens`, `cached_tokens`, `total_tokens`)—never storing API keys, prompt text, or local filesystem paths.
- **TOCTOU-free `os.OpenRoot` confinement:** Both `NewUsageLogger` and `LoadDiskState` now confine directory access through Go's `os.OpenRoot`, combining `root.Lstat` pre-checks with post-open `f.Stat().Mode().IsRegular()` verification on the file descriptor itself to reject symlinks, directories, and FIFOs without `Lstat`-to-`Open` race windows—dropping repo-wide `gosec` `#nosec` annotations from `5` down to `2`.
- **Go `1.26+` floor, CORS & TLS tightening:** Bumped `go.mod` from `1.22` to `1.26` to enforce an actively patched Go runtime within Go's two-release security window, set an explicit `tls.VersionTLS12` floor on the upstream `http.Transport`, stripped upstream `Access-Control-Allow-Origin` headers whenever a request carries no `Origin`, and synchronised `docs/architecture.svg`, `README.md`, and `SPECIFICATION.md`.

## Queuing a 5-Step Clean Architecture Refactor (`#19`–`#23`)

Before tackling multi-panel TUI splitting ([`#17`](https://github.com/diggingdotit/gemtop/issues/17)), I reviewed the 10,350-line Go codebase against Robert C. Martin's Clean Architecture rules, Google Go best practices, and human readability. Rather than risking a monolithic rewrite, we broke the findings into five discrete, independently verifiable issues:

1. [`#19`](https://github.com/diggingdotit/gemtop/issues/19) — Unify atomic `0600` writes and `os.OpenRoot` bounded reads into `internal/fsutil`, introduce typed domain constants, and split `internal/config/config.go`.
2. [`#20`](https://github.com/diggingdotit/gemtop/issues/20) — Replace mutable package-level config singletons and `init()` unmarshaling with an explicit `*config.Catalog` instance.
3. [`#21`](https://github.com/diggingdotit/gemtop/issues/21) — Separate TUI `ViewState` from `stats.GatewayState`, unexport `GatewayState`'s embedded `sync.RWMutex`, extract `StateStore`, and inject a deterministic clock (unlocking clean immutable snapshots for `#17`).
4. [`#22`](https://github.com/diggingdotit/gemtop/issues/22) — Move the loopback HTTP security/telemetry mux into `internal/proxy` and decouple `proxy` via a narrow consumer interface.
5. [`#23`](https://github.com/diggingdotit/gemtop/issues/23) — Decompose the 1,096-line `internal/tui/tui.go`, extract a `defer`-safe `run()` in `cmd/gemtop`, and apply Go 1.26 `min`/`max` idioms.

## Takeaways

- **Prefer pure single-letter shorthands over two-letter hybrids:** Pairing `-x` with `--full-name` via shared `flag.*Var` struct fields respects POSIX/GNU muscle memory—and skipping `-?` avoids unquoted `zsh` glob failures on macOS.
- **Pair `os.OpenRoot` with `f.Stat()` on the opened descriptor:** Checking `root.Lstat` blocks traversal and symlinks upfront, whilst verifying `f.Stat().Mode().IsRegular()` after `OpenFile` closes the residual TOCTOU window cleanly enough for `gosec` without `#nosec` overrides.
- **Track Go's active security support window in `go.mod`:** Moving the minimum toolchain floor to `Go 1.26+` keeps stdlib TLS/HTTP primitives patched and unlocks first-class OS-level directory confinement (`os.OpenRoot`).
- **Enforce data minimisation at the struct boundary:** Defining `UsageLogEntry` with strictly numeric fields and sanitised identifiers guarantees sensitive prompts, keys, and local paths cannot leak into JSONL exports by construction.
- **Sequence architectural refactors leaf-first:** Splitting Clean Architecture improvements into five self-contained issues (`#19`–`#23`) lets every commit pass `-race` tests and SAST gates independently before reshaping the TUI for `#17`.
