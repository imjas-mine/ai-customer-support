# AI Customer Support

Automated email support system built with Python, Gmail API, Supabase (Postgres), FastAPI, and Pydantic AI.

> **Current Status:** Email polling, loop/auto-reply guards, idempotent event tracking with retries, Supabase persistence, and threaded acknowledgement replies are working. AI classification/reply generation and the support dashboard are planned next.

---

## How It Works

```mermaid
flowchart TD
    A[Customer sends email to Gmail] --> B["app/poller.py (polls every N seconds)"]
    B --> C["app/gmail.py: list inbox IDs without 'ai-processed'"]
    C --> D["app/pipeline.py: handle_message()"]
    D --> E{"app/db.py: start_event()"}
    E -- "Already handled / in progress" --> F["Add 'ai-processed' label & return"]
    E -- "New or failed retry" --> G["app/gmail.py: get_message() + get_headers()"]
    G --> H{"app/guards.py: skip_reason()"}
    H -- "Skip (self/sent/auto/bulk)" --> I["Mark event 'skipped' & add label"]
    H -- "Safe to reply" --> J["Upsert ticket & save incoming message"]
    J --> K["Send threaded reply (Auto-Submitted: auto-replied)"]
    K --> L["Save outgoing message, update ticket, mark 'processed'"]
    J -. Error .-> M["Mark 'failed' (retry up to 3x, then label & skip)"]
```

- **Poller (`app/poller.py`)** and **API server (`app/main.py`)** are separate processes. Right now only the poller needs to run for email processing.
- Every outgoing reply sets `In-Reply-To`, `References`, and `threadId` so it stays in the same Gmail thread, and includes `Auto-Submitted: auto-replied` to prevent loops with standard auto-responders.

---

## Project Structure

```text
app/
  config.py          # Loads .env into typed Pydantic Settings
  db.py              # Postgres (Supabase) connection and query helpers
  gmail.py           # Gmail API client, label setup, reply sender, message parsers
  guards.py          # Rules for skipping self-sent, auto-submitted, and bulk mail
  main.py            # FastAPI app (currently exposes GET /health)
  pipeline.py        # Message lifecycle: claim event, guard, save, reply, retry
  poller.py          # Background loop polling Gmail for unprocessed emails
scripts/
  get_refresh_token.py  # One-time OAuth helper to generate GOOGLE_REFRESH_TOKEN
  gmail_check.py        # Quick smoke test to verify Gmail read/reply works
supabase/
  migrations/
    20261227023725_create_tables.sql  # Database schema with RLS enabled
```

---

## Database Schema

Defined in [`supabase/migrations/20261227023725_create_tables.sql`](supabase/migrations/20261227023725_create_tables.sql) (Row Level Security enabled on all tables):

| Table | Purpose |
|---|---|
| `events` | Idempotency & retry log per Gmail message (`processing`, `processed`, `skipped`, `failed`), tracks `attempts`, `error`, and `result` |
| `tickets` | One row per Gmail thread (`open`, `answered`, `escalated`), `category`, `proposed_action` |
| `messages` | Incoming (`in`) and outgoing (`out`) emails linked to a `ticket_id` |
| `knowledge_base` | Planned store for support policies/FAQs (`section`, `title`, `content`) |

---

## Prerequisites

- **Python 3.13+** (see `.python-version`)
- **[uv](https://docs.astral.sh/uv/)** for dependency and virtualenv management
- **Google Cloud project** with the Gmail API enabled and an OAuth desktop client downloaded as `credentials.json` in the repo root (git-ignored)
- **Supabase** project (or local Postgres via Docker + Supabase CLI)

---

## Setup

### 1. Install dependencies

```powershell
uv sync
```

### 2. Configure environment variables

Copy `.env.example` to `.env` and fill in your values:

```powershell
Copy-Item .env.example .env
```

| Variable | Required | Default | Description |
|---|---|---|---|
| `GOOGLE_CLIENT_ID` | Yes | — | Google OAuth client ID |
| `GOOGLE_CLIENT_SECRET` | Yes | — | Google OAuth client secret |
| `GOOGLE_REFRESH_TOKEN` | Yes | — | OAuth refresh token (see step 3) |
| `DATABASE_URL` | Yes | — | Postgres connection string (Supabase) |
| `ANTHROPIC_API_KEY` | Later | — | Anthropic API key for Pydantic AI |
| `CLASSIFIER_MODEL` | No | `anthropic:claude-haiku-5-5` | Model for ticket classification |
| `AGENT_MODEL` | No | `anthropic:claude-sonnet-5-5` | Model for generating support replies |
| `POLL_INTERVAL_SECONDS` | No | `60` (`30` in `.env.example`) | Seconds between Gmail polls |
| `DASHBOARD_USERNAME` | No | `admin` | Planned dashboard username |
| `DASHBOARD_PASSWORD` | No | `""` | Planned dashboard password |
| `PYDANTIC_AI_NO_BANNER` | No | — | Set to `1` to hide Pydantic AI banner |

> Missing any required field in `.env` causes `app/config.py` to raise a validation error on startup.

### 3. Generate a Gmail refresh token

Place `credentials.json` in the project root, then run:

```powershell
uv run python scripts/get_refresh_token.py
```

Complete the browser consent flow and copy the printed `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, and `GOOGLE_REFRESH_TOKEN` into `.env`.

### 4. Apply database migrations

To push to your linked remote Supabase project:

```powershell
supabase db push --remote
```

Or to a local Supabase stack (requires Docker Desktop running):

```powershell
supabase start
supabase db push
```

---

## Running

### Start the email poller

```powershell
uv run python -m app.poller
```

### Run with live reload (`watchfiles`)

On **Windows**, use `uv run python` or the explicit venv path inside `watchfiles` (running bare `"python"` resolves to uv's base Python instead of `.venv`, causing `ModuleNotFoundError`):

```powershell
uv run watchfiles "uv run python -m app.poller" app .env
```

Or (faster restarts):

```powershell
uv run watchfiles ".venv\Scripts\python.exe -m app.poller" app .env
```

### Run the FastAPI server (optional)

```powershell
uv run fastapi dev app/main.py
```

Currently serves `GET /health` → `{"status": "ok"}`.

### Gmail smoke test

```powershell
uv run python -m scripts.gmail_check
```

> Note: `gmail_check.py` sends a real reply to the latest unprocessed email in the inbox.

---

## Guards & Labels

On startup, `Gmail` automatically ensures two Gmail labels exist:

- **`ai-processed`** — applied after an email is handled, skipped, or fails `MAX_ATTEMPTS` (3) times so it isn't reprocessed endlessly.
- **`needs-human`** — reserved for escalated threads (`Gmail.is_escalated()`).

`app/guards.py` (`skip_reason`) skips an email when:

1. It has the `SENT` label (`sent by us`).
2. `From` matches the bot's own address (`from our own address`).
3. `Auto-Submitted` is present and not `"no"` (e.g. `auto-replied`, `auto-generated`).
4. `Precedence` is `bulk`, `list`, or `junk`.

---

## Troubleshooting

- **`ModuleNotFoundError` under `watchfiles` on Windows:** Use `"uv run python -m app.poller"` or `".venv\Scripts\python.exe -m app.poller"` instead of bare `"python -m app.poller"`.
- **`supabase db push` connection refused on `127.0.0.1:54322`:** Add `--remote` to push to your linked Supabase project, or start Docker and run `supabase start` first.
- **Test replies landing in recipient Spam:** Repeated identical placeholder `ACKNOWLEDGEMENT` replies from a personal `@gmail.com` address with `Auto-Submitted: auto-replied` can trigger Gmail's spam filter. Mark them as **Not spam** during testing.

---

## Roadmap

- Replace the static `ACKNOWLEDGEMENT` reply with AI classification and grounded replies using Pydantic AI and `knowledge_base`.
- Wire up `needs-human` escalation and add a per-ticket reply cap to guard against non-standard bot-to-bot loops.
- Expand `app/main.py` with ticket dashboard and API routes.
