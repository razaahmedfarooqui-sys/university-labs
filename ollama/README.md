# Running a Local LLM with Ollama

Model used: gemma3:1b (runs on a normal laptop, no cloud needed)

## Commands
ollama pull gemma3:1b     # download the model
ollama ls                 # list installed models
ollama run gemma3:1b      # chat with the model in the terminal

## Notes
- Ollama also serves a local REST API on port 11434
- Everything runs offline, so data stays private
