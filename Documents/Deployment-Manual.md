# NotifyEngine Deployment Manual

This manual describes how to deploy NotifyEngine for local development and demo use. Everything here is derived from the current codebase (`docker-compose.yml`, `.env.example`, `infra/`, and the workspace `package.json` scripts).

## 1. Prerequisites

- **Node.js 20+** (with npm; the repo pins `npm@11.3.0` as package manager)
- **Docker Desktop** — runs PostgreSQL, Redis, Mailpit, and the ML service
- **Anthropic API key** *(optional)* — enables AI content classification and engagement simulation; without it those features are skipped gracefully

## 2. Install dependencies

```bash
git clone git@github.com:salvatore-ardisi/notifyengine.git
cd notifyengine
npm install
```

The repo is an npm-workspaces monorepo (`apps/*`, `packages/*`) orchestrated with Turborepo. Root scripts: `npm run build`, `npm run dev`, `npm run lint`, `npm run test` (each fans out via `turbo run`).

## 3. Environment setup

Copy the template and edit as needed:

```bash
cp .env.example .env
```

| Variable | Description | Default |
|----------|-------------|---------|
| `DATABASE_URL` | PostgreSQL connection string | `postgresql://notify:notify@localhost:5432/notifyengine` |
| `POSTGRES_USER` / `POSTGRES_PASSWORD` / `POSTGRES_DB` | Used by the Docker Postgres container | `notify` / `notify` / `notifyengine` |
| `REDIS_URL` | Redis connection string | `redis://localhost:6379` |
| `REDIS_PUBSUB_URL` | Dedicated Redis pub/sub connection for the dashboard event bridge (may point at the same instance; subscriber clients must be isolated from command clients) | `redis://localhost:6379` |
| `ML_SERVICE_URL` | ML prediction service URL | `http://localhost:8000` |
| `PORT` | API server port | `3000` |
| `NODE_ENV` | Node environment | `development` |
| `WEBHOOK_HMAC_SECRET` | HMAC secret for webhook signatures — generate with `openssl rand -hex 32` | must be changed |
| `SMTP_HOST` / `SMTP_PORT` | SMTP server (Mailpit in dev) | `localhost` / `1025` |
| `SMTP_USER` / `SMTP_PASS` | SMTP credentials (Mailpit needs none) | empty |
| `SMS_PROVIDER` | SMS provider (dev uses the mock) | `mock` |
| `DASHBOARD_URL` | Dashboard origin, used for CORS | `http://localhost:5173` |
| `LOG_LEVEL` | Pino log level | `debug` |

For AI content classification and engagement simulation, add your Anthropic API key to `.env` (see the comment at the bottom of `.env.example`).

The Node services read the environment from the shell, so export the file before running them:

```bash
export $(grep -v '^#' .env | grep -v '^$' | xargs)
```

## 4. Start infrastructure (Docker Compose)

```bash
docker compose up -d
```

This starts four services on a shared bridge network:

| Service | Image / build | Ports | Notes |
|---------|---------------|-------|-------|
| `postgres` | `postgres:16-alpine` | 5432 | Data persisted in the `pgdata` volume; health-checked with `pg_isready` |
| `redis` | `redis:7-alpine` | 6379 | Data persisted in the `redisdata` volume; health-checked with `redis-cli ping` |
| `ml-service` | built from `apps/ml-service/Dockerfile` | 8000 | FastAPI + XGBoost via uvicorn (`--reload`); waits for Postgres health; models persisted in the `mlmodels` volume. Compose sets `MIN_RETRAIN_SAMPLES=20` for demo responsiveness (code default is 500) |
| `mailpit` | `axllent/mailpit:latest` | 1025 (SMTP), 8025 (web UI) | Local email sink for the real SMTP channel |

The API server, worker, and dashboard are **not** containerized — they run locally (next sections).

## 5. Run database migrations

```bash
export $(grep -v '^#' .env | grep -v '^$' | xargs) && npx tsx infra/migrate.ts
```

The runner (`infra/migrate.ts`) creates a `_migrations` bookkeeping table, then applies any pending `infra/migrations/*.sql` files in sorted filename order (currently `001`–`014`, covering tenants, API keys, channels, notifications, delivery attempts, recipient channel stats, model metadata, usage records, row-level security, and later additions). It is idempotent — already-applied files are skipped.

## 6. Seed test data (optional but recommended)

```bash
export $(grep -v '^#' .env | grep -v '^$' | xargs) && npx tsx infra/seed/devSeed.ts
```

Save the API keys printed to the console — they are shown once and never stored (only SHA-256 hashes are persisted).

## 7. Start the applications

Open a separate terminal for each (each needs the exported `.env`):

**API server** — port 3000:

```bash
export $(grep -v '^#' .env | grep -v '^$' | xargs) && npm run dev --workspace=@notifyengine/api
```

**Worker** — processes the notification queues:

```bash
export $(grep -v '^#' .env | grep -v '^$' | xargs) && npm run dev --workspace=@notifyengine/worker
```

**Dashboard** — port 5173. First create `apps/dashboard/.env` with an API key from tenant registration or the seed output:

```
VITE_API_URL=http://localhost:3000
VITE_API_KEY=ne_test_your_key_here
```

Then:

```bash
npm run dev --workspace=@notifyengine/dashboard
```

(The ML service is already running in Docker from step 4.)

## 8. Verification

1. **API health:** `curl http://localhost:3000/health` → `{"status":"ok"}`
2. **ML service:** `curl http://localhost:8000/health` → healthy response with model status
3. **Register a tenant:**
   ```bash
   curl -X POST http://localhost:3000/v1/tenants/register \
     -H "Content-Type: application/json" \
     -d '{"company_name": "My Company"}'
   ```
   → `201 Created` with `tenant_id`, `api_key`, and `slug`.
4. **Send a notification** (see the User Manual) → `202 Accepted`, then watch the worker log process it.
5. **Email delivery:** open Mailpit at [http://localhost:8025](http://localhost:8025) and confirm the message arrived.
6. **Dashboard:** open [http://localhost:5173](http://localhost:5173) — the overview page should show live stats and a real-time event feed.

## Troubleshooting notes

- If the API returns `503 SERVICE_UNAVAILABLE` on enqueue, Redis (or the queue) is unreachable — check `docker compose ps`.
- If adaptive routing falls back to static priority order, the ML service is down or slow; the worker uses a 2-second timeout and degrades gracefully.
- Rate limiting fails open by design if Redis or the tenant lookup is unavailable (logged as a warning).
