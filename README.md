# MiMo Chat - AI Chatbot Framework

Build intelligent chatbots with memory, tools, and personality. Powered by MiMo-Reasoning-V2.5.

## Features

- **Deep Reasoning** - Multi-step thinking for complex queries
- **Persistent Memory** - Vector-based conversation memory across sessions
- **Tool Calling** - Connect APIs, databases, run code
- **Custom Personality** - YAML-based tone and behavior config
- **Multi-Channel** - Web, Telegram, Discord, Slack, WhatsApp
- **Streaming** - Real-time SSE and WebSocket support

## Quick Start

```bash
pip install mimo-chat

# Create bot
from mimo_chat import Bot, MiMoEngine
bot = Bot(engine=MiMoEngine(model="MiMo-Reasoning-V2.5"))
bot.run(port=8080)
```

## Tech Stack

- Python 3.11
- MiMo-Reasoning-V2.5 (Reasoning engine)
- ChromaDB (Vector memory)
- FastAPI (Web server)
- WebSocket (Streaming)

## License

MIT

## Author

[Jucklie](https://github.com/Jucklie)
