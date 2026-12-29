# Docker Compose Postgres

![Docker](https://img.shields.io/badge/docker-blue?logo=docker&logoColor=white)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

This project uses Docker Compose to set up a PostgreSQL database.

## Demo

```bash
make start
docker compose exec database sh -c 'psql -U "$POSTGRES_USER" -d test_db -c "SELECT * FROM test;"'
```

`make start` reads `.env` for Compose interpolation but does not export those variables into your shell. Running `psql` through `sh -c` inside the container evaluates `$POSTGRES_USER` from the container's environment. The outer command uses single quotes so your host shell does not expand it first.

![Terminal demo: docker compose starts the PostgreSQL container, docker compose ps shows it running, and psql returns the two seeded rows from the test table](docs/demo.png)

## Prerequisites

- Docker
- Docker Compose (v2, using `docker compose`)

## Makefile Commands

### `make start`
Start the Docker container in the background.

### `make stop`
Stops the Docker container.

### `make down`
Removes the Docker containers.

### `make clean`
Removes docker container and deletes the db-data directory.

## Connecting to DB

Host name/address: 127.0.0.1
Port: 5432

## .env

Create `.env` file in root of project.

```env
# Docker Container
POSTGRES_CONTAINER_NAME=your_container_name

# DB
POSTGRES_USER=your_username
POSTGRES_PASSWORD=your_password
```

## Upgrading PostgreSQL versions

This project uses PostgreSQL 19, which stores its cluster in a version-specific subdirectory (`/var/lib/postgresql/19/docker`). The `db-data` volume is mounted at `/var/lib/postgresql` to match that layout. Data directories created by PostgreSQL 17 and earlier are not compatible with the new image and must be migrated instead of reused.

To keep existing data when upgrading from the previous `postgres:17` setup:

1. On the old checkout, with the PostgreSQL 17 container running, dump the database:

   ```bash
   docker compose exec database sh -c 'pg_dump -U "$POSTGRES_USER" -d test_db --clean --if-exists' > backup.sql
   ```

2. Switch to this version, remove the old data directory, and start PostgreSQL 19:

   ```bash
   make clean
   make start
   ```

3. Restore the dump:

   ```bash
   docker compose exec -T database sh -c 'psql -U "$POSTGRES_USER" -d test_db -v ON_ERROR_STOP=1' < backup.sql
   ```

`--clean --if-exists` makes the dump drop the objects created by `init.sql` before restoring the original data. If the database has no data to keep, `make clean && make start` is enough.

## Maintenance

Dependabot is configured in `.github/dependabot.yml` for GitHub Actions updates and Docker Compose image tags. It opens weekly version-update PRs for the PostgreSQL image pinned in `docker-compose.yml` (`postgres:19`). Dependabot does not support security updates for the `docker-compose` ecosystem, so watch PostgreSQL security advisories and bump the pinned tag manually when a security release requires it. Verify any image change with `make clean && make start` and a query against the seeded `test` table. Major version upgrades also require checking the image volume layout and migrating existing data as described in [Upgrading PostgreSQL versions](#upgrading-postgresql-versions).
