# Sequential Knowledge Synthesizer

A FastAPI + LangGraph app that takes a topic and sequentially generates a structured **outline**, detailed **notes**, and a concise **summary** using the Gemini LLM.

## Stack

- **Backend:** FastAPI, LangGraph, LangChain, Gemini (`langchain-google-genai`)
- **Frontend:** Single HTML file served by FastAPI
- **Package manager:** `uv`

---

## Local run (without Docker)

### 1. Install dependencies

```bash
uv sync
```

### 2. Set up environment variables

```bash
cp .env.example .env
# Fill in GOOGLE_API_KEY in .env
```

### 3. Start the server

```bash
uv run uvicorn app:app --app-dir backend --reload
```

Open [http://127.0.0.1:8000](http://127.0.0.1:8000) in your browser.

---

## Local run (with Docker)

### 1. Set up environment variables

```bash
cp .env.example .env
# Fill in GOOGLE_API_KEY in .env
```

### 2. Build and run

```bash
docker compose up --build
```

Open [http://localhost:8000](http://localhost:8000) in your browser.

---

## Pull and run from Docker Hub

```bash
docker pull shbshahriar/sequential-knowledge-synthesizer
docker run --env-file .env -p 8000:8000 shbshahriar/sequential-knowledge-synthesizer
```

Open [http://localhost:8000](http://localhost:8000) in your browser.

---

## Environment variables

| Variable | Required | Description |
|---|---|---|
| `GOOGLE_API_KEY` | Yes | Gemini API key from [Google AI Studio](https://aistudio.google.com/) |
| `LANGCHAIN_API_KEY` | No | LangSmith tracing key |
| `LANGCHAIN_TRACING_V2` | No | Enable LangSmith tracing (`true`/`false`) |
| `LANGCHAIN_PROJECT` | No | LangSmith project name |
