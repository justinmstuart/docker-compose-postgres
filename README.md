# Docker Compose Postgres

![Docker](https://img.shields.io/badge/docker-blue?logo=docker&logoColor=white)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

This project uses Docker Compose to set up a PostgreSQL database.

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

## Maintenance

Dependabot is configured in `.github/dependabot.yml` for GitHub Actions updates. The PostgreSQL base image is pinned in `docker-compose.yml` (`postgres:17`); Dependabot's Docker ecosystem does not scan Compose-only repositories, so bump the pinned tag manually when needed and verify the change with `make clean && make start` and a query against the seeded `test` table.
