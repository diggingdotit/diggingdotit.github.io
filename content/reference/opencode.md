---
title: "OpenCode: Open-Source, Provider-Agnostic AI Coding Agent"
slug: "opencode"
date: 2026-12-04T23:22:00Z
draft: false
categories: ["Reference"]
tags: ["opencode", "coding-agents", "agents-md", "mcp", "ai-tools"]
summary: "Quick reference to OpenCode — the open-source, provider-agnostic AI coding agent with native AGENTS.md, LSP, MCP, and local model support."
---

**OpenCode** is an open-source, terminal-first AI coding agent (also available as a desktop app and IDE extension) designed to stay model-agnostic across cloud APIs and local inference servers.

## Key Features

- **Provider-agnostic:** Connects to 75+ model providers (including Anthropic, OpenAI, and Google) as well as OpenAI-compatible local servers such as [LM Studio](/reference/lm-studio/) (`http://localhost:1234/v1`) or Ollama for offline, on-device workflows.
- **Native `AGENTS.md` support:** Automatically reads repository-root `AGENTS.md` instructions (with `/init` to bootstrap one and graceful fallback to `CLAUDE.md`), fitting cleanly with cross-agent conventions like [ICM](/reference/icm/).
- **LSP-aware context:** Hooks into project Language Server Protocol servers to resolve symbols, references, and diagnostics rather than relying on raw text search alone.
- **MCP extensibility:** Supports local and remote Model Context Protocol (MCP) servers via `opencode.json` / `opencode.jsonc` for adding custom tools and integrations.

## Local Provider Example (`LM Studio`)

```json
{
  "$schema": "https://opencode.ai/config.json",
  "providers": {
    "lmstudio": {
      "settings": {
        "baseURL": "http://localhost:1234/v1"
      }
    }
  }
}
```

## Primary Links

- **Website:** [opencode.ai](https://opencode.ai)
- **Documentation:** [opencode.ai/docs](https://opencode.ai/docs)
- **GitHub Repository:** [anomalyco/opencode](https://github.com/anomalyco/opencode)
