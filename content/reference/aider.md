---
title: "Aider: Model-Neutral Terminal AI Pair Programming"
slug: "aider"
date: 2026-12-04T23:24:00Z
draft: false
categories: ["Reference"]
tags: ["aider", "coding-agents", "git", "local-llm", "ai-tools"]
summary: "Quick reference to Aider — model-neutral terminal AI pair programming via LiteLLM, Tree-sitter repo maps, git-native commits, architect mode, and current provider support."
---

**Aider** is an open-source, terminal-based AI pair programming tool built around Git. Unlike vendor-specific CLIs (Claude Code, Codex CLI, Gemini CLI), it stays strictly **model- and provider-neutral**, routing through **LiteLLM** so you can switch models — or even mix two different providers in one session — with a single flag.

## Why It Stays Agent- & Provider-Neutral

- **LiteLLM backbone:** Connects to cloud APIs, enterprise gateways (Bedrock, Vertex AI, Azure, OpenRouter), and local OpenAI-compatible servers through one `--model <provider>/<model>` interface (`aider --list-models <keyword>`).
- **Per-model edit formats:** Automatically picks the best editing format (`diff`, `udiff`, `diff-fenced`, or `whole`) for each model instead of assuming every LLM follows one vendor's tool-calling schema.
- **Mix-and-match Architect Mode:** Pair any reasoning model as the **Architect** with a faster, cheaper, or local **Editor** model (`--architect --model ... --editor-model ...`) — even across different providers.
- **Convention-file agnostic:** Load any project instructions file (such as `AGENTS.md` or `CONVENTIONS.md`) via `--read AGENTS.md` or `.aider.conf.yml` rather than tying yourself to a tool-specific filename.

## Current Provider Support

While Anthropic's Claude historically led Aider's support and benchmarks, all major frontier providers now have full support (with minor differences in how caching and reasoning budgets are exposed):

| Provider | Support Level | Key Capabilities & Notes |
| :--- | :--- | :--- |
| **Anthropic (Claude)** | Full | Explicit prompt caching (`--cache-prompts`), configurable `--thinking-tokens`, strong diff-edit compliance. |
| **OpenAI** | Full | Native + LiteLLM support, automatic prefix caching, `--reasoning-effort` (`low`/`medium`/`high`); flagship models (`GPT-5`, `o3`) sit at the top of Aider's Polyglot leaderboard. |
| **Google (Gemini)** | Full | Supported via Google AI Studio and Vertex AI; strong large-context handling and upper-tier Polyglot scores (`Gemini Pro` variants). |
| **DeepSeek** | Full | First-class support for `DeepSeek V3` and `R1` with prefix caching; popular low-cost Architect/Editor choice. |
| **Local ([LM Studio](/reference/lm-studio/), Ollama)** | Compatible | Works via OpenAI-compatible endpoints (`lm_studio/<model>`, `ollama_chat/<model>`); smaller models often work best with `--edit-format whole` or paired as an Editor. |

## Core Workflow Features

- **Tree-sitter Repo Map:** Parses classes, functions, and references across the repository to give the model structural awareness of a large codebase in a compact token budget.
- **Git-native safety:** Automatically commits each change with a sensible message and lets you roll back any step immediately with `/undo`.
- **Explicit context control:** Use `/add <file>` for editable files and `/read-only <file>` for specs, rules, or reference docs you don't want modified.

## Quick Commands

```bash
aider --list-models gemini                       # Inspect available models
aider --read AGENTS.md                           # Load project rules read-only
aider --architect                                # Separate architect & editor passes
LM_STUDIO_API_KEY=local aider --model lm_studio/<model>  # Run against LM Studio
```

## Primary Links

- **Website & Docs:** [aider.chat](https://aider.chat/)
- **Supported LLMs:** [aider.chat/docs/llms](https://aider.chat/docs/llms.html)
- **Polyglot Leaderboards:** [aider.chat/docs/leaderboards](https://aider.chat/docs/leaderboards/)
- **GitHub Repository:** [Aider-AI/aider](https://github.com/Aider-AI/aider)
