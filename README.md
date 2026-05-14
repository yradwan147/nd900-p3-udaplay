# Project 3 — UdaPlay Gaming Research Agent (nd900-p3)

Final deliverable for Udacity Agentic AI Nanodegree (nd900),
Project 3.

A **RAG agent + web-search fallback** for the video-game industry.
The agent has three tools:

* `retrieve_game` — semantic search over a local ChromaDB
  collection of 15 game JSON records (Name / Platform / Year /
  Publisher / Genre / Description).
* `evaluate_retrieval` — LLM-as-judge that decides whether the
  retrieved documents actually answer the user's question.
* `game_web_search` — Tavily web search fallback when the local
  vector DB doesn't have enough information.

The state-machine `Agent` orchestrates the three tools in a ReAct
loop (entry → message_prep → llm_processor → tool_executor →
llm_processor → … → termination).

## What's in here

```
Udaplay_01_starter_project.ipynb   notebook 1 — load 15 games into ChromaDB
Udaplay_02_starter_project.ipynb   notebook 2 — define 3 tools + agent + 3 demo queries
lib/                               pre-built Agent / RAG / VectorStore / @tool / messages
games/                             15 game JSON files (001–015)
chromadb/                          local ChromaDB persistent store (created by NB1)
README.md / requirements.txt / LICENSE / .gitignore / .env.example
```

## Dataset

15 hand-curated video-game records, each with the schema:

```json
{
  "Name": "Gran Turismo",
  "Platform": "PlayStation 1",
  "Genre": "Racing",
  "Publisher": "Sony Computer Entertainment",
  "Description": "...",
  "YearOfRelease": 1997
}
```

The records span 1996–2020 across Nintendo, Sony, Microsoft, and
PC platforms. They are the project's own asset — no external
download required.

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
export OPENAI_API_KEY=sk-...
export TAVILY_API_KEY=tvly-...      # optional — for game_web_search
```

## Running

```bash
# Notebook 1 — embed the 15 games into a local ChromaDB store
jupyter nbconvert --to notebook --execute --inplace Udaplay_01_starter_project.ipynb

# Notebook 2 — wire the agent and run 3 demo queries
jupyter nbconvert --to notebook --execute --inplace Udaplay_02_starter_project.ipynb
```

Total cost on the live run: ~$0.05 (OpenAI embeddings + 3 agent
queries with tool calls).

## Demo query outputs (from the committed live run)

| Query | Answer |
|---|---|
| When was Pokémon Gold and Silver released? | "Pokémon Gold and Silver were released in 1999 for the Game Boy Color..." |
| Which one was the first 3D platformer Mario game? | "The first 3D platformer Mario game is **Super Mario 64**, which was released in 1996 for the Nintendo 64..." |
| Was Mortal Kombat X released for PlayStation 5? | "Mortal Kombat X was not released specifically for the PlayStation 5. However, it is playable on the PS5 through backward compatibility with the PlayStation 4 version. (cites Wikipedia)" |

The third query exercises the **web fallback** path — the local
collection does not have a Mortal Kombat record so the agent
correctly calls `game_web_search` and cites the URL.

## Rubric coverage

| Rubric line | Where it's satisfied |
|---|---|
| Prepare and process local video-game JSON dataset for vector database | NB1 cell 13 (loader) |
| Add processed data to ChromaDB with embeddings | NB1 cell 11 (collection) + cell 13 (upsert) |
| Notebook demonstrates semantic search queries | NB1 cell 15 (3 sample queries) |
| `retrieve_game`, `evaluate_retrieval`, `game_web_search` tools implemented | NB2 cells 10 / 12 / 14 |
| Agent attempts internal knowledge, evaluates, falls back to web | NB2 cell 16 instructions + cell 17 demo |
| Clear, structured, well-cited answers | NB2 cell 17 output (especially query 3) |
| At least 3 example queries | NB2 cell 17 (3 queries) |
| Report includes citation | NB2 cell 17 query 3 cites the Mortal Kombat X Wikipedia URL |

## License

MIT.
