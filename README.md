# Snaply Infrastructure

Shared infrastructure for the Snaply platform — PostgreSQL, Redis, Kafka, and MongoDB in a single Docker Compose stack.

## Architecture Overview

```
┌───────────────────────────────────────────────────────────────────────┐
│                              snaply-net                               │
│                                                                       │
│  ┌──────────────┐ ┌──────────┐ ┌──────────────────┐ ┌──────────────┐ │
│  │ PostgreSQL 16│ │ Redis 7  │ │  Kafka 3.6 KRaft │ │  MongoDB 7   │ │
│  │  :5432       │ │  :6379   │ │  :9092 / :29092  │ │  :27017      │ │
│  │              │ │          │ │                  │ │              │ │
│  │ DB: users    │ │          │ │                  │ │ DB: snaply_  │ │
│  │ DB: posts    │ │          │ │                  │ │ notifications│ │
│  │ DB: relations│ │          │ │                  │ │              │ │
│  │ DB: likes    │ │          │ │                  │ │              │ │
│  │ DB: messages │ │          │ │                  │ │              │ │
│  └──────────────┘ └──────────┘ └──────────────────┘ └──────────────┘ │
└───────────────────────────────────────────────────────────────────────┘
```

<!-- TODO: replace with architecture diagram image -->

## Service Port Table

| Service          | Port  | Notes                          |
|------------------|-------|--------------------------------|
| PostgreSQL       | 5432  | Databases: `users`, `posts`, `relations`, `likes`, `messages` |
| Redis            | 6379  | Password-protected             |
| Kafka (internal) | 9092  | Used by containers on snaply-net |
| Kafka (host)     | 29092 | Use this from your local machine |
| MongoDB          | 27017 | Database: `snaply_notifications` |

## Quick Start

```bash
cp .env.example .env
make up
```

Verify healthy:

```bash
docker compose ps
```

All three services should show `healthy` status after ~30 seconds.

## Make Targets

| Target   | Description                                  |
|----------|----------------------------------------------|
| `up`     | Start all services in background             |
| `down`   | Stop all services                            |
| `logs`   | Tail logs from all services                  |
| `reset`  | Stop, wipe all volumes, restart clean        |
