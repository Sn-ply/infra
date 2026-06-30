# Snaply Infrastructure

Shared infrastructure for the Snaply platform — PostgreSQL, Redis, and Kafka in a single Docker Compose stack.

## Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│                      snaply-net                         │
│                                                         │
│  ┌──────────────┐  ┌──────────┐  ┌──────────────────┐  │
│  │ PostgreSQL 16│  │ Redis 7  │  │  Kafka 3.6 KRaft │  │
│  │  :5432       │  │  :6379   │  │  :9092 / :29092  │  │
│  │              │  │          │  │                  │  │
│  │ DB: users    │  │          │  │                  │  │
│  │ DB: posts    │  │          │  │                  │  │
│  └──────────────┘  └──────────┘  └──────────────────┘  │
└─────────────────────────────────────────────────────────┘
```

<!-- TODO: replace with architecture diagram image -->

## Service Port Table

| Service          | Port  | Notes                          |
|------------------|-------|--------------------------------|
| PostgreSQL       | 5432  | Databases: `users`, `posts`    |
| Redis            | 6379  | Password-protected             |
| Kafka (internal) | 9092  | Used by containers on snaply-net |
| Kafka (host)     | 29092 | Use this from your local machine |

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
