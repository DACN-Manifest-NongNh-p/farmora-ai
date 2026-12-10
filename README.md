# Farmora AI service

Python (FastAPI) service behind the Farmora Spring Boot API: builds the knowledge index the assistant answers
from, searches it, and runs the Gemini agent. The browser never calls it directly — the API checks the
Keycloak token, applies the rate limit and forwards.

```
farmora-frontend chat ─▶ farmora-backend API (JWT, rate limit, user role) ─▶ this service ─▶ Elasticsearch
                                                                                        └─▶ Gemini
```

The other parts of Farmora are separate repositories:

| Repository | Relation to this service |
| --- | --- |
| `farmora-backend` | Calls `POST /chat` and `POST /agent/step` (its `AI_SERVICE_URL`). This service reads its `GET /api/public/site` for the live operating rules while indexing; without it, default rules are used. |
| `farmora-frontend` | None directly. Runs the page actions the agent returns, through the API. |

The backend and frontend work without this service; only the assistant chat fails.

## Layout

| Path | Purpose |
|---|---|
| `app/main.py` | FastAPI app and endpoints: `/health`, `/ingest`, `/search`, `/chat`, `/agent/step` |
| `app/config.py` | Settings from environment variables |
| `app/es.py` | Shared Elasticsearch client |
| `app/ingest/` | Knowledge pipeline: load → chunk → embed → index |
| `app/retrieval/` | Hybrid search filtered by role |
| `app/agent/` | Gemini prompts, tools and tool-calling loop |
| `docs/policy/` | The user-facing policies that are indexed (`README.md` and `_original/` are skipped) |
| `elasticsearch/` | Elasticsearch image with the `analysis-icu` plugin |
| `eval/` | Question set for measuring retrieval and answers |

What goes where: written guides and policies are indexed here. Numbers an admin can change
(operating rules) are read live from the API, and per-user data (orders, bids) is
never indexed — the agent reads it through API tools.

## Run with Docker

From the root of this repository (copy `.env.example` to `.env` and add `GEMINI_API_KEY` first):

```bash
docker compose up -d --build
curl http://localhost:8000/health
```

Elasticsearch is on `http://localhost:9200`. To browse it in Kibana: `docker compose --profile dev up -d kibana`,
then open `http://localhost:5601`.

The first start downloads the embedding model (about 2 GB, kept in the `ai-models` volume or in `HF_CACHE_DIR`)
and indexes `docs/policy` (`AUTO_INGEST=always`). Elasticsearch needs about 1 GB of memory (`ES_JAVA_OPTS`).

Start the API from `farmora-backend` too if the live operating rules should be indexed; the container reaches it
at `SITE_API_URL_FROM_DOCKER` (default `http://host.docker.internal:8082`).

### Coming from the single repository

`agri-supply-demand-platform` ran this service from its root `compose.yml`. This repository's Compose project
has a new name (`farmora-ai`), so the index and the downloaded model start empty: the model is downloaded again
unless `HF_CACHE_DIR` points at an existing cache. Run `docker compose down` in the old repository first: both
publish ports 9200 and 8000.

## Run on the host

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
uvicorn app.main:app --reload
```

Run it from the root of this repository: `.env` and `DOCS_DIR=docs` are relative to the working directory.
Elasticsearch still runs in Docker (`docker compose up -d elasticsearch`).

## Configuration

| Variable | Meaning | Default |
| --- | --- | --- |
| `GEMINI_API_KEY` | Gemini key (secret) | — |
| `GEMINI_MODEL` | Gemini model | `gemini-3.5-flash-lite` |
| `ES_URL`, `ES_INDEX` | Elasticsearch and the index alias | `http://localhost:9200`, `policy` |
| `EMBEDDING_MODEL` | sentence-transformers model; changing it needs `POST /ingest` | `BAAI/bge-m3` |
| `DOCS_DIR` | Folder whose `policy/` subfolder is indexed | `docs` (image: `/knowledge/docs`) |
| `SITE_API_URL` | `farmora-backend` API, for `GET /api/public/site` | `http://localhost:8082` |
| `AUTO_INGEST` | `always`, `missing` or `off`: index on start-up | `off` in the app, `always` in compose |

## Deployment

`Dockerfile` builds an image that already contains `app/` and `docs/` (at `/knowledge/docs`), so it needs no mount.
Give it `ES_URL` (an Elasticsearch 8.x with the `analysis-icu` plugin, e.g. the image from `elasticsearch/`),
`GEMINI_API_KEY`, `SITE_API_URL` and a persistent volume at `/models` for the embedding model.

**Security:** do not publish this service to the internet. Its endpoints, `/ingest` included, have no
authentication; only `farmora-backend` should reach it, on a private network, through its `AI_SERVICE_URL`.
The single-node Elasticsearch in `compose.yml` has security switched off and is for local development only.

Resources: CPU-only torch; plan for roughly 3 GB of memory for the service with the model loaded, plus Elasticsearch.
