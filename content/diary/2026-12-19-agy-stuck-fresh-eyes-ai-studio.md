---
title: "Fresh Eyes: When agy Gets Stuck, Pull Into AI Studio"
slug: "agy-ai-studio"
date: 2026-12-19T03:55:00Z
draft: false
categories: ["Diary"]
tags: ["antigravity", "ai-studio", "workflow", "llm", "git"]
summary: "Why pulling a repository's latest GitHub state into Google AI Studio breaks local agent tunnel vision when agy runs out of context or ideas."
---

Every agentic coding session eventually hits the same wall: after enough edits, test retries, and compacted turns, `agy` can develop tunnel vision—repeating variations of the same fix or running short on fresh architectural ideas.

When that happens, the cleanest reset isn't another prompt in the same thread. It is pulling the project's latest committed state from GitHub into **Google AI Studio** and letting a fresh session look at the codebase cold.

## Why a Cold Context Window Works Better

- **Zero sunk-cost bias:** A long local session carries the weight of every failed attempt and partial workaround. A fresh AI Studio import sees only the current repository and specification, not the dead ends that led there.
- **Architectural zoom-out:** Instead of micro-patching the next failing assertion, a clean context naturally asks whether the underlying layout, metric, or abstraction is wrong—which is how `gemtop` `v0.13.0` refocused from raw counters to cost burn and runway.
- **A common multi-tool pattern:** Many developers hit the same ceiling with long-running CLI or IDE agents and intentionally rotate to a second, clean-slate environment (or fresh model session) specifically to break context rot.
- **GitHub stays the single source of truth:** Treat AI Studio as a clean-room design and prototyping lens, then bring only the verified code and docs back to `development` for local `go test -race` and security audits before fast-forwarding to `main`.

## Takeaways

- **Reset the context, not just the prompt:** When an agent loops on the same problem, start fresh from the latest GitHub commit rather than piling more instructions onto a saturated thread.
- **Use AI Studio for clean-slate perspective:** Importing the repo into AI Studio strips away local session baggage and encourages broader structural thinking.
- **Always re-verify locally:** Exported code from a preview environment must still pass local compiler, race-detector, and security-audit gates before hitting `main`.
