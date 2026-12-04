---
title: "LM Studio: Manage & Run Local AI Models with Apple Silicon Speed & Local API"
slug: "lm-studio"
date: 2026-12-04T23:20:00Z
draft: false
categories: ["Reference"]
tags: ["lm-studio", "local-llm", "mlx", "llama-cpp", "ai-tools"]
summary: "Quick reference to LM Studio — managing and running open-weight AI models locally (like Ollama with a full desktop GUI, headless lms CLI, Apple Silicon MLX speed, and local API server)."
---

**LM Studio** is a local AI model manager and runner — in the same family as **Ollama**, but pairing a full desktop GUI with a headless CLI (`lms`). It handles discovering, downloading, configuring, loading, and running open-weight LLMs on your own machine, and exposes a local API server for coding agents and dev tools.

## Core Capabilities

- **Manage & run models cleanly:** Search and download models from Hugging Face, inspect disk sizes and quantisations, tune context length and GPU offload, and load or unload models on demand (including idle `--ttl` auto-unload to free RAM).
- **Dual inference engines:** Runs portable **GGUF** models cross-platform via `llama.cpp` (Windows, Linux, and macOS across CPU, CUDA, ROCm, and Vulkan) and Apple's native **MLX** format on Apple Silicon Macs, optimised for unified memory.
- **Local API server:** Serves whichever models you have loaded on `http://localhost:1234/v1` with OpenAI- and Anthropic-compatible endpoints, making it a drop-in local backend for tools like [OpenCode](/reference/opencode/), [Aider](/reference/aider/), or custom scripts.
- **Headless CLI (`lms`):** Script downloads, memory management, and the background server directly from the terminal without keeping the GUI open.
- **On-device privacy:** Prompts, code, and weights stay entirely local once models are downloaded.

## Handy `lms` Commands

```bash
lms get <model>              # Search and download local models
lms ls                       # List downloaded models on disk
lms load <model> --ttl 3600  # Load a model with idle auto-unload
lms ps                       # Show models currently loaded in memory
lms unload --all             # Unload all models and free RAM
lms server start             # Start the local API server
```

## Primary Links

- **Website:** [lmstudio.ai](https://lmstudio.ai)
- **Documentation:** [lmstudio.ai/docs](https://lmstudio.ai/docs)
- **CLI Reference:** [lmstudio.ai/docs/cli](https://lmstudio.ai/docs/cli)
