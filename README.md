# HikeBot

![Build status placeholder](https://img.shields.io/badge/build-not_configured-lightgrey)
![License placeholder](https://img.shields.io/badge/license-not_specified-lightgrey)
![Version placeholder](https://img.shields.io/badge/version-unreleased-blue)

An AI-assisted hiking knowledge retrieval and group planning app that combines chat, trail matching, and retrieval-augmented trip summaries.

## Overview

HikeBot brings hiking discussions and trip planning into one interface. Users can connect with friends, create groups, and discuss potential hikes. An AI planner detects trip proposals, matches them to available trails, and posts structured planning cards in the conversation.

Features include:

- User registration and login.
- Friend requests and direct messages.
- Group creation, invitations, and membership management.
- Persistent group messages.
- A WebSocket endpoint for real-time group chat.
- Personal AI planning chat.
- Retrieval-augmented generation (RAG) for trip announcements with trail details and gear suggestions.
- Washington Trails Association (WTA) report lookup and hazard context.

## Retrieval-Augmented Planning

The automatic group planner implements a lightweight retrieval-augmented generation (RAG) workflow:

1. **Extract intent:** Use Llama 3.2 to identify the proposed trail and date, with a fuzzy-matching fallback.
2. **Retrieve context:** Match the trail against available database records, seed routes, or fallback fixtures, then search WTA for trip-report text.
3. **Augment the prompt:** Supply trail details, retrieved reports, and keyword-based hazard signals to the model.
4. **Generate and store:** Generate a structured JSON trip announcement and save it to the group conversation.

The pipeline runs as a background task for group messages. Retrieval uses fuzzy string matching and web scraping; this implementation does not include embeddings, FAISS Top-K search, or a distributed document ingestion and indexing pipeline. The personal `/chat` endpoint calls the model without retrieval.

The repository does not include load-test results establishing sub-second query responses or support for 500+ concurrent requests.

## Tech Stack

| Component | Technology |
| --- | --- |
| Frontend | Streamlit |
| Backend | FastAPI, Uvicorn, Pydantic |
| Database | PostgreSQL 16, psycopg2, SQLAlchemy |
| AI | Ollama, Llama 3.2, OpenAI Python client |
| Trail matching | Built-in seed data, TheFuzz |
| Report retrieval | Requests, Beautiful Soup |
| Local environment | Docker Compose |
| Additional service | Redis 7, included in the Compose stack |

## Prerequisites

- Docker with Docker Compose.
- Git.
- An Ollama server reachable from the backend container.
- The `llama3.2` model downloaded in Ollama.
- Internet access for initial downloads and WTA report retrieval.

The containers use Python 3.11. A separate local Python installation is not required for the Docker workflow.

## Installation

### Clone the Repository

Replace `<repository-url>` with the repository's clone URL:

```bash
git clone <repository-url> dsci560_hikebot
cd dsci560_hikebot
```

### Start Ollama

If Ollama is not already running, start a model server:

```bash
docker run -d \
  --name hikebot-ollama \
  --restart unless-stopped \
  -p 11434:11434 \
  -v hikebot-ollama:/root/.ollama \
  ollama/ollama
```

Download the model:

```bash
docker exec -it hikebot-ollama ollama pull llama3.2
```

The group planner expects Ollama at `http://host.docker.internal:11434/v1`.

### Configure the Application

The current Compose file loads these files directly:

- `backend/.env.example`
- `frontend/.env.example`

Copying them to `.env` will not change container configuration unless you also update the corresponding `env_file` paths in `docker-compose.yml`.

The supplied defaults configure the database and frontend connection. Compose sets `OPENAI_API_KEY=ollama` for the backend; this is a placeholder for the local model server, not a paid API credential.

Optional personal-chat settings:

| Variable | Default | Purpose |
| --- | --- | --- |
| `OPENAI_BASE_URL` | `http://host.docker.internal:11434/v1` | OpenAI-compatible model endpoint |
| `OPENAI_MODEL` | `llama3.2` | Personal planning chat model |
| `OPENAI_TIMEOUT` | `8` | Personal planning chat timeout in seconds |
| `BACKEND_URL` | `http://api:8000` in the frontend example | API URL used by Streamlit |

The automatic group planner currently hardcodes its Ollama endpoint and model independently of these personal-chat settings.

### Start the Stack

The frontend build file is named `frontend/dockerfile`. Use an override to select it explicitly:

```bash
cat > compose.local.yml <<'EOF_COMPOSE'
services:
  ui:
    build:
      context: ./frontend
      dockerfile: dockerfile
EOF_COMPOSE

docker compose -f docker-compose.yml -f compose.local.yml up --build -d
```

Initialize the application tables after PostgreSQL and the API container are ready:

```bash
docker compose exec api python -c "from init_db import init_tables; init_tables()"
```

If the database is still starting, wait and retry the initialization command.

### Open the Application

| Service | Address |
| --- | --- |
| Streamlit interface | [http://localhost:8501](http://localhost:8501) |
| FastAPI documentation | [http://localhost:8000/docs](http://localhost:8000/docs) |
| PostgreSQL host port | `localhost:5433` |
| Redis host port | `localhost:6379` |

## Usage

### Personal Planning Chat

Open the Streamlit interface and enter a hiking question, such as:

> Suggest what to pack for a moderate day hike.

The personal chat uses the local model. If the model is unavailable or times out, the endpoint returns a short fallback response.

### Group Planning

1. Register an account and choose an alphanumeric user code of 4–16 characters.
2. Add friends using their user codes.
3. Create or join a group.
4. Send a proposal naming a trail in the seed data, for example:

> Let's go to Mount Baden-Powell tomorrow.

The planner attempts to extract the trail and date, match the trail, retrieve WTA context, and post a structured announcement. A response depends on successful trail matching and model execution.

### API Example

Send a personal planning message:

```bash
curl -X POST http://localhost:8000/chat \
  -H "Content-Type: application/json" \
  -d '{"user_message":"What should I pack for a day hike?"}'
```

The response contains a `reply` field.

## API Overview

| Method | Endpoint | Purpose |
| --- | --- | --- |
| POST | `/auth/signup` | Register a user |
| POST | `/auth/login` | Log in |
| POST | `/chat` | Ask the personal planner |
| GET | `/social/friends` | List friends |
| POST | `/social/friends/add` | Send a friend request |
| GET | `/social/friends/requests` | List pending requests |
| POST | `/social/friends/accept` | Accept a request |
| POST | `/social/friends/dm` | Open or create a direct-message group |
| GET | `/social/groups` | List the user's groups |
| POST | `/social/groups` | Create a group |
| GET | `/social/groups/{group_id}/messages` | Retrieve group messages |
| POST | `/social/groups/{group_id}/messages` | Send a message and trigger planning |

Social endpoints use the `X-Username` and `X-User-Code` headers. See the interactive API documentation for request schemas and additional membership endpoints.

The WebSocket endpoint is `/ws/groups/{group_id}` and accepts `username` and `user_code` query parameters.

## Data Sources and Limitations

- **Trails:** The active route loader uses local seed data. Remote route-loading helpers are present but are not enabled by the current loader.
- **Trip reports:** WTA context is retrieved through web scraping. Results depend on trail coverage, network access, and the website's structure.
- **Weather:** The automatic group planner currently uses mock weather. Weather-related modules exist separately, but the planner does not provide a verified live forecast.
- **Authentication:** This is a development implementation using SHA-256 password hashes and username/user-code headers for social requests.
- **Deployment:** The Compose configuration uses development credentials, exposed service ports, and backend auto-reload.

## Project Structure

| Path | Purpose |
| --- | --- |
| `backend/app.py` | FastAPI application, personal chat, and WebSocket handling |
| `backend/auth_router.py` | Registration and login |
| `backend/social_router.py` | Friends, groups, and messages |
| `backend/auto_planner_service.py` | Automatic group planning pipeline |
| `backend/services/wta_service.py` | WTA search and report retrieval |
| `backend/route_provider.py` | Active route-loading logic |
| `backend/seed_routes.py` | Local trail fixtures |
| `backend/init_db.py` | Application table initialization |
| `backend/migrations/` | SQL schema files |
| `frontend/app.py` | Streamlit entry point |
| `frontend/ui_*.py` | Planning, chat, friends, and group interfaces |
| `frontend/api.py` | Frontend API client |
| `docker-compose.yml` | Local application services |
| `docs/` | Project milestone documentation |

## Development Commands

View service logs:

```bash
docker compose logs -f api ui
```

Restart the backend after configuration changes:

```bash
docker compose up -d --force-recreate api
```

Stop the services:

```bash
docker compose down
```

PostgreSQL data remains in the named Docker volume when the stack is stopped.

## License

No license file is included. Add a `LICENSE` file and update the license badge once a license has been selected.
