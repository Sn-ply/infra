# infra

Shared local infrastructure for Snaply: PostgreSQL 16, Redis 7, and Kafka 3.6 (KRaft mode, no Zookeeper), all on the `snaply-net` Docker network. No application code lives here — just `docker-compose.yml`, a `Makefile`, and Postgres init scripts.

## Ports

| Service          | Port  | Notes                              |
|------------------|-------|-------------------------------------|
| PostgreSQL       | 5432  | Databases: `users`, `posts`         |
| Redis            | 6379  | Password-protected                  |
| Kafka (internal) | 9092  | For containers on `snaply-net`      |
| Kafka (host)     | 29092 | Use this from the host machine      |

## Conventions

- `postgres-init/01-create-databases.sh` creates both the `users` and `posts` databases on first boot — each service owns its own DB, none share schemas.
- Services (`user-service`, `post-service`) run their own migrations independently via `golang-migrate`; this repo only provisions the empty databases.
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
