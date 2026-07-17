# CareBridge

CareBridge is a Flask and PostgreSQL care-matching demo that helps care recipients compare qualified caretakers, review Activities of Daily Living (ADL) services, and manage their profiles. It includes separate client and caretaker experiences, optional AI-assisted matching, and a low-friction Docker setup for reviewers.

## Reviewer Quick Start

No API keys or manual database setup are required.

```bash
git clone https://github.com/nash226/CareBridge.git
cd CareBridge
docker compose up -d --build
```

Open [http://localhost:5004/signin](http://localhost:5004/signin), then choose one of the visible demo buttons:

- **Client Demo** opens the seeded client dashboard.
- **Caretaker Demo** opens the seeded caretaker dashboard.

The demo buttons sign in automatically. Reviewers do not need to type credentials.

### Suggested Review Path

**Client experience**

1. Choose **Client Demo**.
2. Review the personalized dashboard and recommended caretakers.
3. Browse the full caretaker directory.
4. Open AI Matches and edit the client profile.

**Caretaker experience**

1. Log out and choose **Caretaker Demo**.
2. Review the caretaker dashboard.
3. Edit the seeded caretaker profile.

Manual credentials are available for authentication testing:

| Role | Username | Password |
| --- | --- | --- |
| Client | `client1` | `demo123` |
| Caretaker | `caretaker1` | `demo123` |
| Admin | `admin` | `secret123` |

## What It Demonstrates

- Session-based authentication with distinct client and caretaker flows.
- Profile creation and editing for both account types.
- A searchable caretaker directory with services, certifications, rates, and availability.
- AI-assisted matching through Google Gemini when configured.
- Deterministic keyword-based matching when no Gemini key is present.
- A Dockerized Flask and PostgreSQL stack with seeded reviewer data.
- A responsive, accessible interface designed for private-care workflows.

## Tech Stack

- Python 3.12 and Flask
- PostgreSQL and psycopg2
- bcrypt authentication
- Jinja templates and plain CSS
- Google Generative AI SDK, optional
- Docker Compose

## Docker Services

| Service | Purpose | Host port |
| --- | --- | --- |
| `app` | Flask application | `5004` |
| `db` | PostgreSQL database | `5434` |

PostgreSQL is initialized from `seed.sql` the first time the Docker volume is created. The app waits for the database health check before starting.

Useful commands:

```bash
# View service status
docker compose ps

# Follow application logs
docker compose logs -f app

# Stop the stack
docker compose down
```

To reset the database to its original demo state:

```bash
docker compose down -v
docker compose up -d --build
```

## Optional Gemini Matching

CareBridge is fully usable without external API keys. Without Gemini, the app uses its deterministic matching fallback.

To enable Gemini, provide these variables to the `app` service or your local environment:

```bash
GEMINI_API_KEY=your_key_here
GEMINI_MODEL=gemini-2.0-flash
```

## Local Development

Docker is the recommended reviewer path. For direct Flask development:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

A local PostgreSQL database loaded from `seed.sql` is required. Configure it with:

```bash
DB_HOST=localhost
DB_PORT=5432
DB_NAME=carebridgedb
DB_USER=carebridge
DB_PASSWORD=carebridge
SECRET_KEY=replace_for_local_development
DEBUG=true
```

## Project Structure

```text
CareBridge/
|-- app.py                  # Flask routes, authentication, and session flow
|-- ai_matching.py          # Gemini integration and fallback matching
|-- database.py             # PostgreSQL access helpers
|-- seed.sql                # Schema and seeded reviewer accounts
|-- templates/              # Jinja pages
|-- static/carebridge.css   # Responsive application theme
|-- Dockerfile
|-- docker-compose.yml
`-- requirements.txt
```

## Notes

- CareBridge is a portfolio demo and should not be used to store real patient or medical data.
- Demo credentials and Docker database values are intentionally local and non-production.
- Voice controls and ElevenLabs text-to-speech were removed to keep the reviewer experience focused.
