# CinemaForensics

CinemaForensics is a collaborative multi-agent system for analyzing movies. It combines research and specialist agents to investigate plot details, assess consistency, and produce a structured analysis report with findings such as plot holes and a risk verdict.

The project includes a FastAPI backend, a browser-based frontend, conversation follow-ups, and a FAISS-backed memory store.

## Features

- Orchestrates detective, fact-checking, community, ethics, and memory agents.
- Uses movie lookup and web research tools to gather context for an analysis.
- Streams analysis progress to the frontend over WebSockets.
- Supports follow-up questions about an analysis session.
- Offers a fast mode for quicker analysis.

## Run locally

Requirements: Python 3.10 or later and API keys for Anthropic, OMDb, and Tavily.

1. Create and activate a virtual environment, then install dependencies from the repository root:

   ```bash
   python -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```

2. Create a root-level `.env` file and add your API keys:

   ```bash
   cp .env.example .env
   ```

   Replace the placeholder values for `ANTHROPIC_API_KEY`, `OMDB_API_KEY`, and `TAVILY_API_KEY`.

3. Start the server from the repository root:

   ```bash
   uvicorn main:app --reload --host 0.0.0.0 --port 8000
   ```

   Open [http://localhost:8000](http://localhost:8000) for the application, or [http://localhost:8000/docs](http://localhost:8000/docs) for the API documentation. The first run may download the local sentence-embedding model.

## Project layout

- `agents/` — specialist agents and analysis orchestration
- `tools/` — movie lookup, web search, Wikipedia, and vector-store helpers
- `memory/` — conversation memory and the included FAISS index
- `frontend/` — browser interface served by FastAPI
- `main.py` — API and application entry point
- `requirements.txt` — Python dependencies

## Contributors

CinemaForensics is a collaborative project by **Showkath Ali** and **Nandhu Sreedevi Kumar**. Both are contributors. Nandhu's original commits are preserved in this repository's history, alongside Showkath's contribution to this repository.

Original project: [Nsk246/ai-agent-legal](https://github.com/Nsk246/ai-agent-legal)
