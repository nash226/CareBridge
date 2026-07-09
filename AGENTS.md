# CareBridge Agent Notes

CareBridge is a Flask/Postgres demo for matching care recipients with caretakers.

## Run The App

Use Docker for the reviewer path:

```bash
docker compose up -d --build
```

Open `http://localhost:5004`.

Docker services:

- `app`: Flask app on host port `5004`
- `db`: Postgres on host port `5434`

The database is seeded from `seed.sql` when the Docker volume is first created. If seed data looks stale during review, reset with:

```bash
docker compose down -v
docker compose up -d --build
```

Demo sign-in:

- Use the `Client Demo` and `Caretaker Demo` buttons on `/signin` for the reviewer path.
- The buttons auto-login to seeded demo accounts; reviewers should not need to type credentials.

Seeded accounts:

- Client: `client1` / `demo123`
- Caretaker: `caretaker1` / `demo123`
- Admin: `admin` / `secret123`

## Local Development

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

Set these environment variables when running outside Docker:

- `DB_HOST`
- `DB_PORT`
- `DB_NAME`
- `DB_USER`
- `DB_PASSWORD`
- `SECRET_KEY`

Optional integrations:

- `GEMINI_API_KEY` enables Gemini matching. Without it, keyword matching is used.

## Reviewer Workflow

Start at `/`, choose `Client Demo` on `/signin`, then inspect:

- `/dashboard`
- `/caretakers`
- `/ai-matches`
- `/profile/edit`

Also test `Caretaker Demo` on `/signin`, then inspect:

- `/dashboard`
- `/profile/edit`

## Current UI Direction

The current visual direction is a premium private-care/concierge feel: warm ivory surfaces, evergreen primary actions, brass accents, strong contrast, and restrained shadows. Keep copy unchanged unless requested. Keep UI changes in `templates/` and `static/` unless route behavior must change.

Voice controls and ElevenLabs integration were intentionally removed. Do not re-add `voiceover.js`, `voiceover.css`, `elevenlabs_service.py`, or voice API routes unless Nazeer explicitly asks.

## Boundaries

Do not commit secrets. Do not revert unrelated work. Docker/reviewer changes should stay in `Dockerfile`, `docker-compose.yml`, `.dockerignore`, `seed.sql`, and this file unless application behavior requires a scoped change.
