# langgraph-learning-py

Learning and experimenting with [LangGraph](https://github.com/langchain-ai/langgraph) — building a chatbot agent with tool calling, web search, human-in-the-loop, and memory.

## Features

- Stateful graph built with `StateGraph`
- Tool calling with a Tavily web-search tool and a human-assistance (interrupt) tool
- Conversation memory via `MemorySaver` checkpointer

## Setup

1. Create and activate a virtual environment:

   ```bash
   python -m venv venv
   # Windows
   venv\Scripts\activate
   # macOS/Linux
   source venv/bin/activate
   ```

2. Install dependencies:

   ```bash
   pip install langgraph "langchain[deepseek]" langchain-tavily python-dotenv
   ```

3. Configure API keys — copy `.env.example` to `.env` and fill in your own keys:

   ```bash
   cp .env.example .env
   ```

## Usage

Open `test.ipynb` and run the cells, then chat in the input prompt. Type `quit`, `exit`, or `q` to stop.
