# 🤖 AI Agent Workflow — n8n

An agentic AI workflow built with n8n that responds to chat messages,
searches the web in real time, and remembers conversation history.

## 📸 Workflow Overview



![Workflow Diagram](./photo.jpeg)

## 🧩 Components

- **Trigger**: Chat message received
- **AI Agent**: Core reasoning engine
- **Google Gemini Chat Model**: LLM powering the agent
- **SerpAPI**: Real-time web search tool
- **Simple Memory**: Retains conversation context across messages

## 🚀 How to Use

1. Import `workflow.json` into your n8n instance
2. Add credentials:
   - Google Gemini API key
   - SerpAPI API key
3. Activate the workflow
4. Open the chat and start talking to the agent!

## 🛠️ Built With

- [n8n](https://n8n.io) — Workflow automation
- [Google Gemini](https://ai.google.dev) — LLM
- [SerpAPI](https://serpapi.com) — Web search
- n8n Simple Memory — Conversation history

## 📁 Files

| File | Description |
|------|-------------|
| `workflow.json` | Exported n8n workflow |
| `photo.jpeg` | Workflow diagram screenshot |

## 👩‍💻 Author

**Satya** — [LinkedIn](https://linkedin.com/in/satyeabattu)
