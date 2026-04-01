# 🤖 Claude Code — Free Local Setup Guide (Ollama)

Run **Claude Code locally for free** using Ollama — no API key, no subscription, and full privacy.

---

## 📌 Overview

Claude Code is a powerful AI coding assistant that normally requires access to :contentReference[oaicite:0]{index=0}’s cloud API.

Using :contentReference[oaicite:1]{index=1}, you can run compatible models locally on your own machine:

- ❌ No API key required  
- ❌ No monthly cost  
- ✅ Works offline after setup  
- ✅ Full data privacy (your code never leaves your system)

This guide walks you through the **complete setup from scratch**.

---

## 🧪 Prerequisites

Make sure your system meets the following:

- OS: Windows (Git Bash / WSL), macOS, or Linux  
- RAM:
  - Minimum: 8 GB  
  - Recommended: 16 GB+  
- Storage: 10–35 GB free  
- Internet: Required only for initial downloads  

👉 You do **NOT** need:
- Anthropic account  
- API key  
- Credit card  

---

# ⚙️ Step 1 — Install Ollama

Ollama is the local engine that runs AI models.

---

### 🐧 macOS / Linux

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

---

### 🪟 Windows

1. Visit: https://ollama.com  
2. Download the `.exe` installer  
3. Install like a normal application  

---

### ✅ Verify Installation

```bash
ollama --version
```

Expected output:
```
ollama version 0.14.0 or higher
```

⚠️ Required version: **0.14.0+**

---

# 🧠 Step 2 — Download an AI Model

Choose a model based on your system capability:

| System | Model | Command | Size |
|------|------|--------|------|
| Low-end (8 GB RAM) | Llama 3.2 3B | `ollama pull llama3.2:3b` | ~2 GB |
| Mid-range (16 GB RAM) | Qwen2.5-Coder 7B | `ollama pull qwen2.5-coder:7b` | ~5 GB |
| High-end (32 GB+) | Qwen2.5-Coder 32B | `ollama pull qwen2.5-coder:32b` | ~20 GB |
| Any system (cloud fallback) | Qwen3-Coder | `ollama pull qwen3-coder` | cloud |

---

### Example (Powerful System)

```bash
ollama pull qwen2.5-coder:32b
```

---

### 💡 Tip

For best performance:
- Choose models with **32k–64k token context**
- Recommended: Qwen2.5-Coder / Qwen3-Coder

---

# 📦 Step 3 — Install Claude Code

---

### 🐧 macOS / Linux

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

Reload shell:

```bash
source ~/.bashrc
# or
source ~/.zshrc
```

---

### 🪟 Windows (PowerShell)

```powershell
irm https://claude.ai/install.ps1 | iex
```

---

### ✅ Verify Installation

```bash
claude --version
```

If error appears:
- Restart terminal
- Reload shell config

---

# 🔗 Step 4 — Connect Claude Code to Ollama

By default, Claude connects to cloud APIs.  
We override it to use local Ollama.

---

### 🐧 macOS / Linux

```bash
echo 'export ANTHROPIC_AUTH_TOKEN="ollama"' >> ~/.bashrc
echo 'export ANTHROPIC_API_KEY=""' >> ~/.bashrc
echo 'export ANTHROPIC_BASE_URL="http://localhost:11434"' >> ~/.bashrc

source ~/.bashrc
```

👉 For Zsh users, replace `.bashrc` with `.zshrc`

---

### 🪟 Windows (PowerShell)

```powershell
$env:ANTHROPIC_AUTH_TOKEN = "ollama"
$env:ANTHROPIC_API_KEY = ""
$env:ANTHROPIC_BASE_URL = "http://localhost:11434"
```

⚠️ To make permanent:
- System Properties → Advanced → Environment Variables

---

# 🚀 Step 5 — Run Claude Code Locally

Navigate to your project:

```bash
cd /path/to/your/project
```

Run Claude:

```bash
claude --model qwen2.5-coder:32b
```

Or:

```bash
claude --model llama3.2:3b
```

---

### ⚡ One-Line Shortcut

```bash
ANTHROPIC_AUTH_TOKEN=ollama ANTHROPIC_BASE_URL=http://localhost:11434 ANTHROPIC_API_KEY="" claude --model qwen2.5-coder:32b
```

---

## 🎯 What You Can Do

- Generate code  
- Fix bugs  
- Refactor projects  
- Explain logic  
- Build features  

All locally, without sending data externally.

---

# 🛠️ Common Problems & Fixes

| Problem | Cause | Fix |
|--------|------|-----|
| Connection refused | Ollama not running | `ollama serve` |
| Model not found | Incorrect model name | `ollama list` |
| Slow responses | CPU mode | Use GPU / optimize setup |
| command not found: claude | PATH issue | Restart terminal / `source ~/.bashrc` |
| Prompted for Anthropic login | Env variables missing | Re-check Step 4 |

---

# 🔒 Privacy Benefits

- No data leaves your system  
- No cloud dependency  
- No usage limits  
- Fully offline after setup  

---

# 🧠 Use Cases

- Secure coding environments  
- Offline development  
- Sensitive codebases  
- Learning & experimentation  

---

# 📜 License

This guide is for educational and personal use.

---

## ✅ End of Guide
