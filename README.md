# CareBridge

CareBridge is a Flask and Postgres care-matching demo that helps clients compare qualified caretakers, review ADL services, and manage profile information in a polished reviewer-ready interface.

The current build is optimized for a fast portfolio review: Docker starts the app and database together, demo sign-in buttons log reviewers directly into seeded accounts, and the UI uses a premium private-care visual direction with warm ivory surfaces, evergreen actions, brass accents, and strong contrast.

## What It Demonstrates

- Client and caretaker account flows with session-based authentication.
- Demo login buttons for a low-friction reviewer experience.
- Client and caretaker profile creation and editing.
- A caretaker directory with services, certifications, rates, and availability.
- AI-assisted caretaker matching through Google Gemini when configured.
- Keyword-based matching fallback when no Gemini API key is available.
- Dockerized Flask and Postgres stack with seeded demo data.

Voice controls and ElevenLabs text-to-speech were intentionally removed to keep the demo focused and production-ready.

## Tech Stack

- Python 3.12
- Flask
- PostgreSQL
- psycopg2
- bcrypt
- Google Generative AI SDK, optional
- Jinja templates
- Plain CSS
- Docker Compose

## Quick Start With Docker

From this project directory:

```bash
docker compose up -d --build
```

Open:

```text
http://localhost:5004
```

Docker services:

| Service | Purpose | Host port |
| --- | --- | --- |
| `app` | Flask application | `5004` |
| `db` | PostgreSQL database | `5434` |

The database is seeded from `seed.sql` the first time the Docker volume is created.

## Demo Review Path

Go to `/signin` and use the visible demo buttons:

- `Client Demo`: logs in as the seeded client account.
- `Caretaker Demo`: logs in as the seeded caretaker account.

Seeded credentials are still available for local testing:

| Role | Username | Password |
| --- | --- | --- |
| Client | `client1` | `demo123` |
| Caretaker | `caretaker1` | `demo123` |
| Admin | `admin` | `secret123` |

Recommended reviewer flow:

1. Start at `/`.
2. Open `/signin`.
3. Choose `Client Demo`.
4. Review `/dashboard`, `/caretakers`, `/ai-matches`, and `/profile/edit`.
5. Log out, choose `Caretaker Demo`, then review `/dashboard` and `/profile/edit`.

## Optional AI Matching

CareBridge works without external API keys. If `GEMINI_API_KEY` is not set, the matching service falls back to deterministic keyword-based matching.

To enable Gemini:

```bash
GEMINI_API_KEY=your_key_here
GEMINI_MODEL=gemini-2.0-flash
```

When enabled, Gemini analyzes client needs, ADL requirements, urgency, complexity, and caretaker fit. The app still keeps the UI functional if the AI service is unavailable.

## Environment Variables

Docker Compose provides the database settings automatically. For local non-Docker development, set:

```bash
DB_HOST=localhost
DB_PORT=5432
DB_NAME=carebridgedb
DB_USER=your_username
DB_PASSWORD=your_password
SECRET_KEY=your_secret_key
DEBUG=true
```

Optional:

```bash
GEMINI_API_KEY=your_key_here
GEMINI_MODEL=gemini-2.0-flash
```

## Local Development Without Docker

Use Docker for the recommended reviewer path. For local Flask development:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

You will need a local PostgreSQL database loaded from `seed.sql`.

## Reset Seed Data

If demo data looks stale or you want a clean seeded database:

```bash
docker compose down -v
docker compose up -d --build
```

This removes the Postgres volume and reruns the seed script.

## Smoke Checks

Health of the rendered app:

```bash
curl -i http://localhost:5004/
curl -i http://localhost:5004/signin
```

Demo login and profile check:

```bash
rm -f /tmp/carebridge.cookies
curl -sS -c /tmp/carebridge.cookies -b /tmp/carebridge.cookies \
  -L -d "demo_account=client" http://localhost:5004/signin

curl -sS -b /tmp/carebridge.cookies http://localhost:5004/profile/edit
```

## Project Structure

```text
CareBridge/
|-- app.py                  # Flask routes and session flow
|-- ai_matching.py          # Gemini and fallback matching service
|-- database.py             # Postgres access helpers
|-- seed.sql                # Schema and demo seed data
|-- templates/              # Jinja pages
|-- static/carebridge.css   # Current premium UI theme
|-- Dockerfile
|-- docker-compose.yml
|-- .dockerignore
|-- AGENTS.md               # Agent/reviewer handoff instructions
`-- README.md
```

## Reviewer Notes

- Keep copy changes minimal unless explicitly requested.
- Keep reviewer-facing UI work in `templates/` and `static/`.
- Do not re-add voice controls or ElevenLabs integration unless explicitly requested.
- Do not commit secrets or local `.env` files.
