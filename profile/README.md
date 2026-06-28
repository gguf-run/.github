# gguf-run

CLI tools for working with GGUF format models on Hugging Face Hub.

## Tools

| Tool | Install | What it does |
|------|---------|-------------|
| [finder](https://github.com/gguf-run/finder) | `go install github.com/gguf-run/finder@latest` | Search Hugging Face for GGUF model files |
| [gguf-run](https://github.com/gguf-run/gguf-run) | `go install github.com/gguf-run/gguf-run@latest` | Search, download, and run with llama.cpp |

## Quick start

```bash
go install github.com/gguf-run/finder@latest
go install github.com/gguf-run/gguf-run@latest

finder -q tinyllama -json
gguf-run -q tinyllama
```

## Why GGUF?

GGUF is the file format used by [llama.cpp](https://github.com/ggerganov/llama.cpp)
and its derivatives ([Ollama](https://ollama.com), [LM Studio](https://lmstudio.ai))
for running quantized LLMs on consumer hardware. These tools make it easy
to discover and download GGUF files without browsing the web.

---

## Local development

This repo is the org profile. The actual tool source code lives in
separate repositories cloned as subdirectories:

```
finder/    ← github.com/gguf-run/finder
gguf-run/  ← github.com/gguf-run/gguf-run
```

Each subdirectory has its own `.git` and remote.
