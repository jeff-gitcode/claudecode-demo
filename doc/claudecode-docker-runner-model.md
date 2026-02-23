# Step-by-Step Guide: Run Claude Code for FREE with Docker Model Runner (Local Models)

---

# Objective

Run Claude Code using a local open-source model via Docker Model Runner so you can use it:

* ✅ Completely FREE
* ✅ Offline
* ✅ No API costs
* ✅ No Claude Pro subscription required

---

# Prerequisites

## Hardware Requirements

Minimum recommended:

* RAM: **16GB minimum (32GB recommended)**
* Storage: **50GB free space**
* CPU: Modern multi-core processor
* OS:

  * Windows 10/11
  * macOS
  * Linux

---

## Software Requirements

Install the following:

### 1. Install Docker Desktop

Download from:

https://www.docker.com/products/docker-desktop/

Install and start Docker.

Verify:

```bash
docker --version
```

---

### 2. Install Claude Code CLI

Install using npm:

```bash
npm install -g @anthropic-ai/claude-code
```

Verify:

```bash
claude --version
```

---

# Step 1 — Enable Docker Model Runner

Open:

Docker Desktop → Settings

Go to:

**Features in Development**

Enable:

✅ Model Runner
✅ Enable host-side TCP support

Save and restart Docker.

---

# Step 2 — Download a Local Coding Model

Open Docker Desktop.

Go to:

**Models tab**

Search for:

Recommended:

* qwen3-coder

Click:

**Pull**

Wait for download.

Size: ~16GB

# Use a smaller model — try a smaller quantization or different model:
docker model unload
docker model rm ai/qwen3-coder:latest
docker model pull llama.cpp:qwen2.5-coder:1b
docker model run llama.cpp:qwen2.5-coder:1b

docker model pull ai/qwen3

docker model run ai/qwen3

---

# Step 3 — Verify Model is Running

Docker Model Runner exposes API at:

```
http://localhost:12434

```

This acts like Claude API but runs locally.

---

# Step 4 — Configure Claude Code to Use Docker Instead of Claude API

Set environment variables.

---

## Windows (PowerShell)

```powershell
setx ANTHROPIC_AUTH_TOKEN docker
setx ANTHROPIC_BASE_URL http://localhost:12434


$env:ANTHROPIC_AUTH_TOKEN = "docker"
$env:ANTHROPIC_BASE_URL = "http://localhost:12434"
```

Restart terminal.

---

## Mac/Linux

```bash
export ANTHROPIC_AUTH_TOKEN=docker
export ANTHROPIC_BASE_URL=http://localhost:12434
```

---

# Step 5 — Run Claude Code Using Local Model

Start Claude Code:

```bash
claude --model ai/qwen3-coder
```

You should see:

Instead of:

Claude Opus / Sonnet

You will see:

ai/qwen3-coder

---

# Step 6 — Test It

Example prompt:

```text
Create a simple Hello World nextjs app
```

The model will generate code locally.

No API usage.

No cost.

---

# Step 7 — Verify It is FREE

You will notice:

No billing

No token usage

Everything runs locally.

---

# How It Works (Architecture)

```
Claude Code CLI
      │
      │
      ▼
Docker Model Runner API
(localhost:12434)
      │
      ▼
Local AI Model (Qwen3-Coder)
      │
      ▼
Response back to Claude Code
```

No internet required.

---

# Step 8 — Daily Usage

Whenever you want to use:

Open terminal:

```bash
claude --model ai/qwen3-coder
```

Done.

---

# Optional — Make It Default Model

You can create alias:

Mac/Linux:

```bash
alias claude-local="claude --model ai/qwen3-coder"
```

Windows PowerShell:

```powershell
Set-Alias claude-local claude
```

---

# Benefits

* FREE forever
* Private
* Offline
* No subscription
* No limits

---

# Limitations

* Slower than cloud models
* Uses more RAM
* Large download size

---

# Troubleshooting

---

## Problem: Claude tries to use paid model

Solution:

Verify:

```bash
echo $ANTHROPIC_BASE_URL
```

Must show:

```
http://localhost:12434
```

---

## Problem: Model not found

Solution:

Make sure Docker model is pulled.

Open Docker Desktop → Models

---

## Problem: Slow performance

Normal for first run.

---

# Best Models Recommended

| Model          | Purpose         |
| -------------- | --------------- |
| qwen3-coder    | Best coding     |
| llama3         | General         |
| deepseek-coder | Advanced coding |

---

# Final Result

You now have:

Fully FREE Claude Code

Running locally

Offline

No subscription

---

# Done 🎉

---
