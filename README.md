# Cuperal QuickChat

This is a simple and easy-to-use AI interface built for Ollama. You can customise the API in the HTML file for other AI providers.

## Features

- Welcome screen
- Sleek UI
- Message bubbles
- Gemma 3 270m as the default model
- Error handling
- Markdown support

## Snapshot

![Snapshot of QuickChat](QuickChatSnapshot.png)

## How to host it

You can host QuickChat by doing running these:
1. `ollama serve`
2. `cd ~/path/to/quickchat`
3. `python3 -m http.server 8000 --bind 0.0.0.0`
