# 01 – Running Ollama from the CLI

**Goal:** Pull and run a small LLM locally using [Ollama](https://ollama.ai/).

## Steps

```bash
# install (macOS)
brew install ollama
ollama serve   # starts the local daemon

# pull a small model (good for 8GB RAM)
ollama pull llama3.2:3b

# run it interactively
ollama run llama3.2:3b

