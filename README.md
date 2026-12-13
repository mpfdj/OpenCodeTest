## Installation
winget source update
winget install Ollama.Ollama
winget install --id Anomaly.OpenCode -e

ollama pull qwen3:14b
ollama pull qwen2.5-coder:7b
ollama pull qwen2.5-coder:3b

setx OLLAMA_NUM_THREADS 4
setx OLLAMA_CONTEXT_LENGTH 8192
setx OLLAMA_FLASH_ATTENTION 1
setx OLLAMA_KV_CACHE_TYPE q8_0
dir env:

Maak een opencode.json bestand aan voor qwen3:14b, git and vanilla javascript and php

cd C:\Users\mpfde\OneDrive\Documents\github\php\src\OpenCodeTest
opencode
/models