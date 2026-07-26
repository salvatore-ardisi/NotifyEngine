# NotifyEngine User Manual

NotifyEngine is a multi-tenant notification delivery service with ML-powered adaptive channel routing. You send notifications through a REST API; the system picks the best delivery channel per recipient (email, SMS, or WebSocket) using an XGBoost engagement model, with static priority routing as a fallback. This manual covers registering a tenant, authenticating, sending notifications, checking status, and using the dashboard. All examples assume a local deployment (see the Deployment Manual); the API listens on `http://localhost:3000`.

## 1. Register a tenant

Registration is public (no auth) and creates your tenant with default channels and an API key:

```bash
curl -X POST http://localhost:3000/v1/tenants/register \
  -H "Content-Type: application/json" \
  -d '{"company_name": "My Company"}'
```

Response: `201 Created` with `tenant_id`, `api_key`, and `slug`. New tenants start on the `free` plan (rate limit 10 req/s, monthly quota 10,000, up to 3 channels). Registering the same company name twice returns `409 DUPLICATE_TENANT`.

**Save the API key immediately — it is shown once and never stored.** Only its SHA-256 hash is kept server-side. Keys look like `ne_test_…` (or `ne_live_…` in production mode).

## 2. API key authentication

Every endpoint except `/health`, `POST /v1/tenants/register`, and the engagement tracking pixel requires a bearer token:

```
Authorization: Bearer ne_test_your_key_here
```

Keys are verified with a constant-time hash comparison and honor revocation and expiry. All requests are scoped to your tenant — multi-tenant isolation is enforced in PostgreSQL with (forced) row-level security, not just application code.

Rate limits are per tenant. Responses include `X-RateLimit-Limit`, `X-RateLimit-Remaining`, and `X-RateLimit-Reset`; exceeding the limit returns `429 RATE_LIMIT_EXCEEDED` with a `Retry-After` header and `retry_after_ms` in the body.

## 3. Send a notification

```bash
curl -X POST http://localhost:3000/v1/notifications \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -d '{
    "recipient": "user@example.com",
    "subject": "Test notification",
    "body": "Hello from NotifyEngine!",
    "priority": "standard",
    "routing_mode": "adaptive"
  }'
```

Response: `202 Accepted` — the notification is queued, not delivered synchronously:

```json
{
  "id": "…",
  "status": "queued",
  "priority": "standard",
  "routing_mode": "adaptive",
  "status_url": "/v1/notifications/…",
  "request_id": "…"
}
```

### Request fields

| Field | Required | Description |
|-------|----------|-------------|
| `recipient` | yes | Recipient identifier (e.g. email address), 1–255 chars |
| `body` | yes | Message body (plain text) |
| `subject` | no | Subject line, up to 500 chars |
| `body_html` | no | HTML body variant |
| `priority` | no | `critical`, `high`, `standard` (default), or `bulk` — selects the queue, its concurrency, and its retry policy |
| `routing_mode` | no | `adaptive` (default, ML picks the channel), `static` (channel priority order), or `forced` (use `force_channel`) |
| `channel_preference` | no | Ordered list of preferred channels |
| `force_channel` | no | Channel to use with `routing_mode: "forced"` |
| `metadata` | no | Arbitrary key/value object |

Validation errors return `400` with `{"error": {"code": "VALIDATION_ERROR", "message": …}, "request_id": …}`.

### Idempotency

Pass an `Idempotency-Key` header to make retries safe: a repeated key returns the original notification as `200` instead of enqueuing a duplicate.

## 4. Check notification status

**Single notification** (includes delivery attempts and the routing decision):

```bash
curl http://localhost:3000/v1/notifications/NOTIFICATION_ID \
  -H "Authorization: Bearer YOUR_API_KEY"
```

**List with cursor pagination:**

```bash
curl "http://localhost:3000/v1/notifications?limit=10" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

Returns a `data` array plus `pagination` (`nextCursor`, `hasNextPage`, `limit`).

**Summary counts:**

```bash
curl http://localhost:3000/v1/notifications/summary \
  -H "Authorization: Bearer YOUR_API_KEY"
```

Returns `total`, `delivered`, `failed`, `queued`, `processing`.

Notification lifecycle: `queued` → `processing` → `delivered` or `failed`; permanently failed jobs land in a dead-letter queue with status `dlq`. Failed deliveries retry with exponential backoff (attempt count and base delay depend on priority), and per-channel circuit breakers automatically reroute around unhealthy channels.

### Engagement tracking

Email deliveries embed a 1×1 tracking pixel. When it loads (`GET /v1/engagement/track?nid=NOTIFICATION_ID`, no auth), the delivery attempt's `engaged` field is set — this feeds the adaptive routing model.

### Other useful endpoints

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/routing/model` | Current ML model version, AUC, feature count, training sample size |
| `GET` | `/v1/routing/model/history` | Past model versions and metrics |
| `GET` | `/v1/routing/recipients` | Recipients with routing data |
| `GET` | `/v1/routing/recipients/:recipient/engagement` | A recipient's engagement history |
| `GET` | `/v1/routing/engagement-comparison` | Static vs adaptive engagement comparison |
| `GET` | `/v1/model/info` / `/v1/model/features` | ML service model metadata and feature definitions |
| `POST` | `/v1/simulation/run` | Run a demo scenario (`security_blast`, `marketing_campaign`, `channel_failure`, `cold_start`) |
| `POST` | `/v1/simulation/retrain` | Trigger ML model retraining |

## 5. Dashboard overview

The dashboard (default `http://localhost:5173`) authenticates with your API key (`VITE_API_KEY` in `apps/dashboard/.env`) and updates in real time over Socket.IO — delivery completions, circuit breaker state changes, engagement events, retrains, and DLQ entries stream in live. It supports light/dark mode (follows your system preference, toggleable and persisted).

| Page | Path | What it shows |
|------|------|---------------|
| Dashboard | `/dashboard` | Overview stats, live event feed, notification counts |
| Notifications | `/notifications` | Full notification list with a compose form |
| Routing Intelligence | `/routing` | ML model metrics, per-channel prediction scores, feature importance, explore-vs-exploit labeling |
| Simulation | `/simulation` | Launch preset scenarios, trigger retraining, view results |
| Data Transparency | `/transparency` | Model metrics, notification audit log, static-vs-adaptive comparison chart, recipient intelligence |
| Tenants | `/tenants` | Tenant management |
| Settings | `/settings` | Configuration |

**Note on demo features:** the Simulation pages and the engagement simulator generate synthetic traffic and AI-simulated engagement labels for demonstrating the adaptive learning loop; genuine engagement comes from the email tracking pixel. SMS uses a mock provider in development.
