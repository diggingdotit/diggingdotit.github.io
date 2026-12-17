---
title: "Adversarial Review Pre-Flight Script & Global AGENTS.md Routing"
slug: "review-preflight"
date: 2026-12-17T00:50:00Z
draft: false
categories: ["Diary"]
tags: ["antigravity", "agents-md", "security", "bash", "workflow", "code-review"]
summary: "Adding review-preflight.sh to the versioned AI toolkit for deterministic multi-language hotspot inventories across Go, Swift, Rust, and Bash, and wiring it into global AGENTS.md routing."
---

Following on from our earlier [Antigravity Go security pipeline](/diary/agy-go-security/), today I rounded out the `ai_toolkit` repository by verifying, wiring in, and committing `tools/review-preflight.sh`—a deterministic pre-flight inventory script for adversarial code reviews across Go, Swift, Rust, and Bash codebases.

## Why a Pre-Flight Inventory Script?

When asking an AI agent to perform a security audit or pre-release code review, letting it wander through a repository file by file wastes context and makes it easy to miss subtle boundary conditions. Just as `go-local-audit.sh` offloads compiler, race, and SAST checks to deterministic local tools before spending reasoning tokens, `review-preflight.sh` front-loads the mechanical reconnaissance of an audit into a single bounded, reproducible snapshot.

Running under `set -euo pipefail` with zero external dependencies beyond standard POSIX utilities (`find`, `grep`, `awk`, `wc`, `git`), the script auto-detects Go, Swift, Rust, and Bash source files and prints six bounded sections (capped at 60 lines each to keep context tight):

1. **Repo Footprint:** Detected languages, production file count, production LOC, active Git branch and short status, plus an automatic scope recommendation (`FULL` for `<=10k` production LOC; `DIFF-SCOPED` for `>10k` LOC).
2. **File-I/O, Network & Subprocess Parity:** High-risk primitives such as `os.OpenRoot`, `exec.Command`, `FileManager`, `URLSession`, `unsafe`, `Command::new`, `eval`, `rm -rf`, and `curl`.
3. **Concurrency & Shutdown Lifecycle:** Goroutines, `WaitGroup`/`errgroup`, tickers, signal handling, Swift `Task`/`DispatchQueue`, Rust `tokio::spawn`/`Arc<Mutex`, and shell `trap`/`wait` sites.
4. **Time, Cold-Start & Cooldown Hotspots:** Clock reads, rollover/midnight logic, cooldown timers, and duration arithmetic.
5. **Ignored Errors, Panics & Boundary Checks:** Blank-identifier assignments, deferred `Close()` calls, `.unwrap()`/`.expect()`, empty `catch {}` blocks, URL parsing, and CLI flag boundaries.
6. **Runtime Version & Local Path Drift:** Toolchain version declarations across code and docs alongside accidental machine-local path leaks.

## Wiring It Into Global `AGENTS.md` Routing

An unreferenced script sitting in `tools/` only gets used when remembered manually. Checking the toolkit showed that our other local tool (`go-local-audit.sh`) was already wired into the canonical global `AGENTS.md` under a dedicated **Go Security Domain Configuration** section, whilst `review-preflight.sh` had no routing rule yet.

To keep both tools consistent, I added a matching **Adversarial Code Review Pre-Flight (Go, Swift, Rust, Bash)** section to `AGENTS.md` with three explicit rules:

- **Run pre-flight first:** Whenever a code review, security audit, or pre-release audit is requested in a Go, Swift, Rust, or Bash workspace, run `review-preflight.sh .` before manually reading files.
- **Follow the scope recommendation:** Use the `FULL` (`<=10k` LOC) versus `DIFF-SCOPED` (`>10k` LOC) signal to decide whether to inspect every production file or focus on changed files and their peers.
- **Verify against surrounding code:** Treat the script output as a deterministic starting index rather than a finished audit, verifying every hotspot in context before reporting findings.

## Validation, Docs Sync & Clean History

Before committing on `main`, I ran the full validation suite against `tools/review-preflight.sh` (`bash -n`, `shellcheck` with zero warnings, `--help`, and a live smoke test against `ai_toolkit` itself), updated `README.md` so the repository index documents `AGENTS.md`, `skills/go-security.md`, `tools/go-local-audit.sh`, and `tools/review-preflight.sh` alongside the AI Personas catalogue, and added `CHECKPOINT.md` to `.git/info/exclude` so ephemeral session state stays unversioned even inside sandboxed shells. Everything landed as three atomic Conventional Commits mirroring the repository's existing history:

- `feat(tools): add review-preflight.sh adversarial review inventory script`
- `docs(agents): add global routing for review-preflight.sh`
- `docs(readme): document AGENTS.md, skills, and native pre-flight tools`

## Takeaways

- **Tools only compound when they are wired into agent routing:** Putting a helper script in `tools/` is only half the job—adding a concise trigger and three-step rule in global `AGENTS.md` ensures agents actually invoke it automatically.
- **Bound reconnaissance output to protect context:** Capping each hotspot category at 60 lines and auto-selecting `FULL` versus `DIFF-SCOPED` scope gives auditors a fast, deterministic map without flooding the prompt.
- **Treat pre-flight grep output as an index, not a verdict:** Deterministic scans reliably surface I/O, concurrency, and error-handling hotspots, freeing reasoning effort for verifying real bugs in the surrounding source code.
- **Keep toolkit changes atomic and lint-clean:** Separating the script commit from the `AGENTS.md` routing commit—and verifying with `bash -n`, `shellcheck`, and a live smoke test—keeps the toolkit easy to audit and maintain.
