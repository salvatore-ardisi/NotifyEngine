# NotifyEngine

**ML-powered notification delivery with adaptive channel routing.**

NotifyEngine learns each recipient's delivery preferences per context - which channel works, at what hour, on which day, for what kind of content - instead of following a static preference table. Every send is scored by an XGBoost model over 19 features including time-of-day and day-of-week patterns, engagement recency, and per-recipient delivery history.

🔗 **[notifyengine.io](https://notifyengine.io)** · 📖 **[Architecture docs, diagrams & build history →](https://github.com/salvatore-ardisi/notifyengine/wiki)**

## What's in here

Turborepo monorepo, four services:

| App | Stack | Role |
|---|---|---|
| `apps/api` | Express + TypeScript | Auth, validation, rate limiting, enqueue, Socket.IO dashboard events |
| `apps/worker` | Node.js + BullMQ | Feature extraction, ML routing calls, delivery, outcome recording |
| `apps/ml-service` | Python + FastAPI + XGBoost | Per-channel engagement prediction, training, model registry |
| `apps/dashboard` | React + Vite | Real-time analytics, routing explainability, scenario launcher |

Infrastructure: Postgres 16 (forced row-level security for multi-tenancy), Redis 7 (queues, rate limiting, pub/sub), Docker Compose for local dev.

## Highlights

- **Adaptive routing with honest exploration**: epsilon-greedy channel selection; every decision records full per-channel scores and whether it was exploitation or exploration
- **Reliability as a first-class concern**: 4 priority queues with per-priority backoff, DLQ, per-channel circuit breakers with half-open recovery, 2s ML timeout with graceful fallback to static routing
- **Synthetic engagement harness**: LLM-driven recipient personas generate labeled training data so the full retrain loop (6-hour cycle, AUC-gated promotion, versioned registry) runs before production traffic exists - engagement is explicitly stored as simulated
- **Security posture**: SHA-256-hashed API keys with constant-time comparison, RLS enforced below the application layer, idempotency keys, proper 429 semantics

## Getting started

See the **[Deployment Manual](Documents/Deployment-Manual.md)** for full setup, and the **[User Manual](Documents/User-Manual.md)** for the API walkthrough.

## Project history

NotifyEngine was founded and architected by Salvatore Ardisi. V1 was built with a 6-person capstone team at Pace University (CS691, Spring 2026) organized around the product; course deliverables use standardized role titles per class requirements. Full sprint history, retrospectives, and design artifacts are on the [wiki](https://github.com/salvatore-ardisi/notifyengine/wiki). Currently being rebuilt solo - v2 in progress.
