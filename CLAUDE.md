# infra

Shared local infrastructure for Snaply: PostgreSQL 16, Redis 7, Kafka 3.6 (KRaft mode, no Zookeeper), and MongoDB 7, all on the `snaply-net` Docker network. No application code lives here — just `docker-compose.yml`, a `Makefile`, and Postgres init scripts.

## Ports

| Service          | Port  | Notes                              |
|------------------|-------|-------------------------------------|
| PostgreSQL       | 5432  | Databases: `users`, `posts`, `relations`, `likes`, `messages` |
| Redis            | 6379  | Password-protected                  |
| Kafka (internal) | 9092  | For containers on `snaply-net`      |
| Kafka (host)     | 29092 | Use this from the host machine      |
| MongoDB          | 27017 | Database: `snaply_notifications`    |

## Conventions

- `postgres-init/01-create-databases.sh` creates the `users`, `posts`, `relations`, `likes`, and `messages` databases on first boot — each service owns its own DB, none share schemas.
- Services (`user-service`, `post-service`, `relation-service`, `like-service`, `message-service`) run their own migrations independently via `golang-migrate`; this repo only provisions the empty databases.
- `notification-service` owns its own MongoDB database (`snaply_notifications`) — no migrations, collections are created implicitly on first insert.
- `.env` is git-ignored; copy `.env.example` before first run.

## Commands

```bash
cp .env.example .env
make up       # start all, background
make down     # stop all
make logs     # tail logs from all services
make reset    # stop, wipe volumes, restart clean
docker compose ps   # verify all three show "healthy" (~30s after up)
```
