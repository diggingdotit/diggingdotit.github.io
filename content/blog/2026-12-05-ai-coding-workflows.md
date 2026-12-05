---
title: "From AI IDEs to No Editor: Choosing an AI Coding Workflow"
slug: "ai-coding-workflows"
date: 2026-12-05T00:15:00Z
draft: false
categories: ["Blog"]
tags: ["ai-tools", "coding-agents", "ide", "antigravity", "aider", "opencode", "lm-studio", "ai-assisted"]
summary: "Mapping today's AI coding workflows along the spectrum from AI-first IDEs and local runners through terminal agents to the 'no editor' Post-IDE shift — plus how pricing models compare."
ai_disclosure: "This article was outlined, curated, and edited by a human with writing assistance provided by AI."
---

> **Disclosure:** *This article was outlined, curated, and edited by a human, with copy generation and structuring assisted by AI.*

It is a wild time to be writing software. For decades, the developer workspace meant one human, one keyboard, and a heavyweight editor or IDE. In a very short span, that assumption has fractured across an entire spectrum: from **AI-first IDEs** with inline diffs, to **terminal-first coding agents**, all the way to experienced engineers questioning whether they need a traditional code editor open at all.

If you feel overwhelmed by the pace of new releases, you aren't alone. The frontier models themselves are common knowledge by now; what has really split is the **workflow layer** sitting on top of them — and the deeper question of where human attention belongs once code production is no longer the bottleneck.

Here is how the modern AI coding landscape maps out across four distinct workflows, how their pricing models compare, and how to pick a setup that keeps you productive instead of endlessly tweaking configs.

---

## Mapping the Ecosystem

Assuming the underlying LLMs as a given, modern AI coding setups are built from four layers:

| Layer | Key Players | Core Value Proposition |
| :--- | :--- | :--- |
| **AI-First IDEs** | Google Antigravity, Cursor, Windsurf, Zed, VS Code | Visual control: codebase indexing, inline diffs, and multi-file agent edits right inside the editor. |
| **Local Model Runners** | [LM Studio](/reference/lm-studio/), Ollama | Complete data privacy. Download, manage, and serve open-weight models directly on your own hardware. |
| **CLI & Terminal Agents** | [Aider](/reference/aider/), [OpenCode](/reference/opencode/), Antigravity (`agy`), Claude Code, Codex CLI, Gemini CLI | Git-native, terminal-first agents that map repositories, run tests, and apply changes across files. |
| **Verification & Guardrails** | Test suites, linters, mutation tests, CI, `AGENTS.md` | Deterministic safety nets that let you trust agent output — essential as you move toward editor-free workflows. |

---

## The Landscape: Editors, Runners, Agents, and Guardrails

### Next-Gen AI IDEs & Environments

- **[Google Antigravity](https://antigravity.google)** — Google's agent-first development platform spanning a standalone desktop app/IDE, extensions, and the `agy` CLI on one shared harness. Unlike single-vendor tools, Antigravity natively includes non-Google models (such as Anthropic Claude Opus and Sonnet) alongside Google's Gemini lineup under one roof.
- **[Cursor](https://cursor.com)** — A customised VS Code fork that popularised real-time repository indexing, inline editing, and multi-file agent loops inside the editor.
- **[Windsurf](https://windsurf.com)** — An agentic IDE focused on keeping the AI and developer working side by side with shared workspace state and live terminal awareness.
- **[VS Code](https://code.visualstudio.com) + Extensions** — The incumbent editor, relying on extensions like [GitHub Copilot](https://github.com/features/copilot) or [Continue](https://www.continue.dev) to layer AI workflows onto a familiar setup.
- **[Zed](https://zed.dev)** — A fast, collaborative editor built in Rust with native, low-latency LLM and agent integration.
- **[JetBrains AI](https://www.jetbrains.com/ai/)** — Deeply integrated contextual assistance across IntelliJ, WebStorm, GoLand, and PyCharm.
- **[Replit](https://replit.com)** — Browser-first development with built-in agent workflows that take a prompt straight through to a hosted app.

### Local Model Runners (Privacy & Offline)

- **[LM Studio](/reference/lm-studio/)** — Cross-platform desktop app, headless `lms` CLI, and local API server for managing and running open-weight models (`llama.cpp` and Apple Silicon `MLX`), alongside their newer Bionic desktop agent.
- **[Ollama](https://ollama.com)** — Lightweight, CLI-driven local runner that packages open models into a clean background daemon with an OpenAI-compatible API.
- **[Open WebUI](https://github.com/open-webui/open-webui)** — Feature-rich, self-hosted web interface that connects to local backends like Ollama or LM Studio for a private chat workspace.
- **[llama.cpp](https://github.com/ggml-org/llama.cpp)** — The low-level C/C++ inference engine powering fast local execution across consumer CPUs and GPUs.

### CLI & Agentic Terminals

- **[Aider](/reference/aider/)** — Model-neutral, git-native terminal pair programmer with Tree-sitter repo maps, Architect Mode, and clean automatic commits.
- **[OpenCode](/reference/opencode/)** — Open-source, provider-agnostic coding agent with native `AGENTS.md`, LSP, MCP, and local model support.
- **[Antigravity CLI (`agy`)](https://antigravity.google)** — The terminal interface for Google Antigravity, sharing the same agent harness, skills, rules, and built-in multi-model lineup (both Gemini and Claude models) as the desktop app and IDE.
- **[Claude Code](https://docs.anthropic.com/en/docs/claude-code)** — Anthropic's terminal agent. Natively targets Claude models (directly or via Amazon Bedrock and Vertex AI); non-Anthropic models aren't hosted natively, though pointing `ANTHROPIC_BASE_URL` at an Anthropic-Messages-compatible backend (such as Ollama, LM Studio, or a LiteLLM proxy) lets you route to local or third-party models.
- **[Codex CLI](https://github.com/openai/codex)** — OpenAI's open-source terminal agent. Built for OpenAI models out of the box, with built-in support for custom `model_providers` in `~/.codex/config.toml` (and `codex --oss`) so you can wire in local runners like Ollama or LM Studio — or any third-party gateway speaking the OpenAI Responses API (`/v1/responses`).
- **[Gemini CLI](https://github.com/google-gemini/gemini-cli)** — Google's open-source terminal agent focused specifically on Gemini models via Google AI Studio or Vertex AI.

### Verification & Guardrails (What Enables "No Editor")

- **Automated test harnesses:** Unit tests, integration tests, acceptance tests, and mutation testing turn "does this look right?" into a deterministic pass/fail gate an agent can iterate against on its own.
- **Static checks & CI:** Formatters, type-checkers, linters, secret scanners, and pre-commit hooks catch regressions automatically before code leaves your machine or lands on `main`.
- **Plain-Markdown context (`AGENTS.md` / [ICM](/reference/icm/)):** Explicit repo rules, boundaries, and architecture pointers keep agents aligned across sessions without repeating instructions in every prompt.

---

## Four Coding Workflows

Choosing a setup right now is a game of trade-offs along a spectrum — from staying close to every line in a visual editor to stepping back and steering autonomous agents through tests and constraints:

### 1. The Visual Native (Antigravity IDE, Cursor, Windsurf, or Zed)

- **The setup:** Stay inside an AI-first editor for day-to-day feature work, using inline edits, side-by-side diffs, and integrated chat panels.
- **The why:** **High visual clarity and low friction.** Seeing diffs live in your editor makes exploratory UI work, unfamiliar codebases, and hands-on tweaks feel natural.
- **The catch:** Tighter coupling to a specific editor (and often a proprietary subscription), with a risk of still treating the AI as fast autocomplete rather than letting it run end-to-end loops.

### 2. The Local Pioneer (LM Studio / Ollama + Open Tooling)

- **The setup:** Run open-weight models via [LM Studio](/reference/lm-studio/) or Ollama and wire the local API into [OpenCode](/reference/opencode/), [Aider](/reference/aider/), Zed, or [Continue](https://www.continue.dev) in VS Code.
- **The why:** **Zero API costs and complete data privacy.** When working on proprietary code, sensitive data, or offline on a flight, local inference removes the cloud boundary altogether.
- **The catch:** Bounded by your local RAM and GPU. You will still spend some time tuning context lengths, quantisation, and model choice.

### 3. The Terminal Commando (Antigravity `agy` / Aider / OpenCode / Claude Code / Codex)

- **The setup:** Work primarily in the terminal with a CLI coding agent backed by frontier cloud models, using Git diffs and tests to review each step.
- **The why:** **Speed, repeatability, and git-native flow.** You describe a change in plain English; the agent maps the repository, edits the right files, runs your test suite, and leaves a clean commit while you stay in control of the diff.
- **The catch:** Requires comfort reviewing diffs in the terminal and setting clear permissions for shell commands.

### 4. The "No Editor" / Post-IDE Camp

- **The setup:** Dropping the heavyweight IDE altogether in favour of orchestrating coding agents directly from the terminal or an agent harness — treating code generation as automated output and focusing human attention on specs, architecture, and verification.
- **The why:** **The core engineering risk has shifted from code production to code verification.** Industry veterans have pushed this shift into the open — **Kent Beck** (creator of Extreme Programming and TDD) has written about a *"Post-IDE"* world and [posted on LinkedIn](https://www.linkedin.com/posts/kentbeck_i-just-deleted-vs-code-from-my-dock-feels-activity-7533885988180217856-4fQW) about deleting VS Code from his dock, noting that modern IDEs *"solve a bunch of problems I no longer have"* once work moves to terminal coding agents. Similarly, **Robert C. Martin ("Uncle Bob")** sparked a heated [July 2026 debate on X](https://x.com/unclebobmartin/status/2080257779395154409) by stating he avoids manually reading agent-written code altogether to keep up with agent throughput, relying instead on an automated gauntlet of unit tests, acceptance tests, complexity/CRAP metrics, and mutation testing.
- **The catch:** Only holds up if your automated verification is genuinely airtight. Without strong tests, security gates, and architectural boundaries, skipping code review quickly turns into fragile "vibe coding" and lost codebase ownership.

---

## Free vs. Freemium & Paid Tools

Pricing changes quickly in this space, so it is more useful to group tools by **pricing model** than by current dollar figures:

- **Free & open-source (local hardware or BYOK):** [Aider](/reference/aider/), [OpenCode](/reference/opencode/), Ollama, `llama.cpp`, Open WebUI, Continue, Codex CLI, and Gemini CLI — alongside the linters, test frameworks, and CI guards that power verification. The software itself is free: you pay nothing when running local models, or pay your chosen model provider directly via API keys or an existing account.
- **Free core + optional paid tiers (Freemium):** The most common pattern for desktop apps and AI IDEs.
  - **Zed** and **[LM Studio](/reference/lm-studio/)** are typical examples: Zed's editor, collaboration, and bring-your-own-key / local-model hooks are free while paid plans add Zed-hosted cloud models and edit predictions; LM Studio's local app, `lms` CLI, and local Bionic workflows are free while optional paid tiers add hosted cloud models and higher limits.
  - **Google Antigravity (`agy`)**, **Cursor**, **Windsurf**, **GitHub Copilot**, and **Replit** all offer free starter quotas and scale up through paid individual or team subscriptions for heavier agent usage and flagship models.
- **Paid / usage-backed by default:** **Claude Code** (free CLI binary, backed by a paid Claude plan, pay-as-you-go API, Bedrock, or Vertex unless pointed at a local runner like Ollama) and **JetBrains AI** (paid tiers alongside JetBrains IDEs).

---

## Finding Your Sanity

Tool fatigue is real, and you do not have to go all-in on deleting your IDE tomorrow — or stay trapped inside one forever. The most practical approach is to build a small, deliberate toolkit and let your **verification maturity** dictate how hands-off you go:

- **Invest in guardrails first:** Strong tests, linters, security checks, and a lean `AGENTS.md` pay off in every workflow — and are the price of entry for leaning into terminal-first or editor-free development.
- **Keep an editor when visuals help:** Use VS Code, Zed, Antigravity IDE, Cursor, or JetBrains when exploring unfamiliar code, tweaking UI, or inspecting tricky diffs.
- **Let terminal agents handle the heavy lifting:** Drop into [Antigravity (`agy`)](https://antigravity.google), [Aider](/reference/aider/), [OpenCode](/reference/opencode/), Claude Code, or Codex CLI for multi-file refactors, test-driven loops, and git-native work.
- **Keep a local fallback ready:** Having [LM Studio](/reference/lm-studio/) or Ollama on standby lets you pivot offline whenever privacy or cost demands it.

Whether you live in an AI IDE or delete your editor from the dock altogether, the centre of gravity has moved: less typing syntax, more specifying intent and verifying outcomes. Pick the workflow that matches the level of trust your tests can actually back up.
