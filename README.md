# Offerday

FastAPI app that wires the Offerday landing + SMS-login pages and a
personalized dashboard (статистика / отклики / чаты / настройки) to the
hh.ru auth flow (`HHClient` from `app/services/job_sites/hh/hh.py`).

## Layout

```
app/
  main.py                          FastAPI app & page routes
  config.py                        env-driven settings (incl. DATABASE_URL)
  services/
    auth.py                        /auth/request-code, /auth/verify-code, /auth/logout
    job_sites/hh/
      hh.py                        HHClient (OTP login, captcha, vacancy responses)
      resume_parser.py             stub — replace with your parser
  schemas/resume.py                Resume Pydantic model (extend as needed)
  db/
    base.py, session.py            SQLAlchemy 2.0 async engine + session (asyncpg)
    users.py                       lazy-create User + Subscription on first login
    dashboard_data.py              query helpers per dashboard page
    models/                        User, Subscription, Resume,
                                     PlatformCredential,
                                     ActionLog, JobRun
  templates/                       Jinja templates:
                                     landing.html, login.html,
                                     dashboard.html, responses.html,
                                     chats.html, settings.html
  static/                          local Google Fonts + Phosphor icons
alembic/                           Alembic migrations + env (async-aware)
alembic.ini                        Alembic config (DATABASE_URL is read from env)
docker-compose.yml                 Local Postgres for dev
requirements.txt
.env.example
```

## Run

The app talks to PostgreSQL only — there is no SQLite fallback.  The
fastest way to get going is the bundled `docker-compose.yml`, which
spins up a Postgres 16 container with credentials that match
`.env.example` out of the box.

1. Start Postgres and create the `.env` file:
   ```sh
   docker compose up -d db
   cp .env.example .env          # edit TWOCAPTCHA_KEY / SESSION_SECRET
   ```
2. Create a virtualenv and install dependencies:
   ```sh
   python3 -m venv .venv
   . .venv/bin/activate
   pip install -r requirements.txt
   ```
3. Apply database migrations:
   ```sh
   alembic upgrade head
   ```
4. Start the server:
   ```sh
   uvicorn app.main:app --reload --port 8000
   ```
   Or use the convenience launcher (does steps 2–4 for you):
   ```sh
   ./run.sh
   ```
5. Open http://localhost:8000 — landing.
   `/login` — phone form. After successful SMS login the user is
   redirected to `/dashboard` and gets the full personal cabinet:
   `/dashboard`, `/responses`, `/chats`, `/settings` (all session-protected,
   redirect to `/login` if not signed in).

## Auth flow

1. `POST /auth/request-code  { phone }` — calls `HHClient.begin_otp_login`,
   solves hh.ru captcha via 2captcha, hh.ru sends SMS. **Can take 3–5 min** —
   the frontend keeps a loader visible the whole time.
2. `POST /auth/verify-code   { code }`  — calls `HHClient.complete_otp_login`,
   then `is_authenticated()`. On success, raises a session cookie
   (`offerday_session`) and the UI redirects to `/dashboard`.
3. `POST /auth/logout` — clears the session cookie (the sidebar's sign-out
   button posts here). hh.ru cookies in the DB are kept (so the next login
   can reuse them and skip captcha). To force a full logout, set
   `platform_credentials.status = 'expired'` (or delete the row) for the
   `(user_id, 'hh')` pair.

## Hh session cookies

Cookies live in the DB column `platform_credentials.encrypted_session`
(one row per `(user_id, 'hh')`, encrypted with a Fernet key derived from
`SESSION_SECRET`). They're written on first login and reused on subsequent
ones — no on-disk pickle files anymore. During the OTP flow (between
`/auth/request-code` and `/auth/verify-code`) cookies live in the
in-memory bridge `_OTP_BRIDGE` in `app.services.job_sites.hh.hh`, then
migrate to the DB inside `verify-code`.

## What's a stub

- `app/schemas/resume.py` — `Resume` model is minimal (full_name, raw_text, …).
  Extend with the fields you actually populate from `resume_parse`.
- `app/services/job_sites/hh/resume_parser.py` — `resume_parse(text)` just
  captures the raw text + a best-effort name. Replace with your real parser.

The auth flow itself does **not** depend on the resume parser — it only calls
`HHClient.get_resume_id()`, which is a self-contained BeautifulSoup parser.

## Database

Schema lives in `app/db/models/*.py` (SQLAlchemy 2.0 declarative) and
all query code runs through async sessions (`AsyncSession`,
`create_async_engine`, `asyncpg`).  PostgreSQL is the only supported
backend — `DATABASE_URL` must be a `postgresql+asyncpg://...` DSN, and
the app will refuse to start with anything else.

Schema changes are managed by Alembic:

```sh
# Apply pending migrations
alembic upgrade head

# After editing models in app/db/models/, generate a new migration
alembic revision --autogenerate -m "<short description>"
alembic upgrade head

# Roll the last migration back if you regret it
alembic downgrade -1
```

`alembic/env.py` reads the same `DATABASE_URL` as the app and uses an
async engine internally, so migrations run against the same Postgres
instance with no extra configuration.  `app.main:lifespan` no longer
calls `Base.metadata.create_all` — Alembic owns the schema end-to-end.

The hh.ru session is the source of truth for "who is logged in".
`app.db.users.ensure_user_for_session` is a **read-only** lookup that
returns the existing `users` row keyed by phone (or `None` if there is
no matching row — in which case the caller clears the session and
redirects to `/login`). Creation of new `users` rows happens exclusively
in `/auth/verify-code` after successful OTP — there is no longer a
"silent auto-create on first dashboard hit", which previously caused
stale signed cookies to resurrect users after a DB wipe.

### Working with the async session

In FastAPI endpoints, depend on `app.db.session.get_db`:

```python
from fastapi import Depends
from sqlalchemy.ext.asyncio import AsyncSession
from app.db.session import get_db

@router.get("/things")
async def list_things(db: AsyncSession = Depends(get_db)):
    rows = (await db.execute(select(Thing))).scalars().all()
    return rows
```

`get_db` opens one transaction per request (commits on success,
rolls back on exceptions).  In workers / scripts that are not driven
by FastAPI, use the `session_scope()` async context manager from the
same module — same semantics, no DI required.

The four dashboard pages render real data when it exists in the DB and
collapse to empty-state messages when it doesn't:
* `/settings` — `Resume`, `PlatformCredential`,
  `User.telegram_chat_id` are wired in directly.
* `/dashboard`, `/responses`, `/chats` — currently always render their
  empty states, because the schema doesn't yet model applications,
  conversations, or telegram-vacancies (those tables are listed as
  TODOs in `app/db/models/user.py`). Once those tables land, plug them
  into `app/db/dashboard_data.py` and the templates will start
  rendering rows automatically.

## Caveats

- 2captcha solving is paid and slow. Without `TWOCAPTCHA_KEY`,
  `/auth/request-code` returns 500.
- `HHClient` talks to hh.ru directly with a regular User-Agent. If DataDome
  starts challenging the requests you'll see `hh_blocked` from
  `/auth/request-code` — there's a comment in `hh.py:fetch_html` about
  switching to `curl_cffi` if needed.
