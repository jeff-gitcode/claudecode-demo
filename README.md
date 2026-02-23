# Claude Code + Ollama

Run a coding AI locally with **Claude Code + Ollama** — no API costs, no subscriptions.

![Claude Code launch demo](./doc/claude-launch-demo.gif)

---

## 🧠 Overview

This setup allows Claude Code to connect to locally hosted LLMs via Ollama instead of Anthropic’s cloud API.

### Benefits

- ✅ No token fees
- ✅ No monthly subscriptions
- ✅ Fully local & private
- ✅ Works offline
- ✅ Great for experimentation

---


# 🚀 Step-by-Step Setup

---

## 1️⃣ Install Ollama

### macOS / Linux / WSL

```bash
curl -fsSL https://ollama.com/install.sh | sh
ollama --version

```

### windows

```bash
irm https://ollama.com/install.ps1 | iex

ollama --version

```

### pull local model

```bash
ollama pull qwen3-coder-next:latest

ollama pull glm-4.7-flash
ollama pull qwen3-coder
ollama pull gpt-oss:20b

ollama list
```

### Install Claude Code

```bash
# mac
curl -fsSL https://claude.ai/install.sh | bash
claude --version

# windows
irm https://claude.ai/install.ps1 | iex
claude --version
```

### Point Claude Code to Ollama

```bash
# mac
export ANTHROPIC_AUTH_TOKEN=ollama
export ANTHROPIC_API_KEY=""
export ANTHROPIC_BASE_URL=http://localhost:11434

echo 'export ANTHROPIC_AUTH_TOKEN=ollama' >> ~/.bashrc
echo 'export ANTHROPIC_API_KEY=""' >> ~/.bashrc
echo 'export ANTHROPIC_BASE_URL=http://localhost:11434' >> ~/.bashrc

# windows
$env:ANTHROPIC_AUTH_TOKEN = "ollama"
$env:ANTHROPIC_API_KEY = ""
$env:ANTHROPIC_BASE_URL = "http://localhost:11434"

# persistent (PowerShell)
setx ANTHROPIC_AUTH_TOKEN "ollama"
setx ANTHROPIC_API_KEY ""
setx ANTHROPIC_BASE_URL "http://localhost:11434"
# restart terminal/IDE to pick up persistent values

# check env
echo $env:ANTHROPIC_AUTH_TOKEN
```

###  Launch Claude Code with Local Model

```bash

claude --model gpt-oss:20b
claude --model qwen3-coder

ollama launch claude
```

### Final Result

You now have:

Local AI coding assistant

No API costs

Full privacy

Offline capability

Enjoy your free forever AI setup 🚀

---

## 📘 Docker Model Runner (Alternative)

Prefer Docker Model Runner instead of Ollama?

See: [Run Claude Code for FREE with Docker Model Runner](./doc/claudecode-docker-runner-model.md)

---

