# AGENTS.md

## Project overview

Docker Compose Postgres is a small template repository that starts a PostgreSQL 17 development database with Docker Compose, seeds a `test` table through `init.sql`, and exposes the database on `127.0.0.1:5432`. A `.env` file is required for the container name and database credentials, and the Makefile wraps common Compose commands.

## Repository map

- `docker-compose.yml`: PostgreSQL service, port binding, environment variables, network, and volume mounts.
- `makefile`: `start`, `stop`, `down`, and `clean` targets.
- `init.sql`: schema and seed data for the `test` table; runs only when the database is initialized for the first time.
- `README.md`: demo commands, Makefile reference, connection details, and `.env` template.
- `.github/dependabot.yml`: weekly GitHub Actions and Docker Compose image updates.
- `docs/`: demo and social-preview images.
- `SECURITY.md`: security reporting policy.

## Setup and development commands

Create a `.env` file from the template in `README.md`, then use the Makefile from the repository root:

```bash
docker compose config
make start
make stop
make down
make clean
```

`make clean` is destructive: it stops/removes the container and deletes `./db-data`. Use it only when you intend to wipe the local database, and use it when verifying a clean initialization or image-tag change.

Verify the seeded table with the container environment (the `.env` variables are not automatically exported into the host shell):

```bash
docker compose exec database sh -c 'psql -U "$POSTGRES_USER" -d test_db -c "SELECT * FROM test;"'
```

## Coding conventions and safeguards

- Keep the database port bound to `127.0.0.1` unless exposing it is an intentional, documented change.
- Never commit `.env`, credentials, or `db-data/`; both are gitignored.
- Keep `docker-compose.yml`, `README.md`, and `.github/dependabot.yml` in sync for image tags, environment variables, and maintenance instructions.
- Treat `init.sql` as first-initialization seed data: changing it requires `make clean && make start` to verify the new database state.
- Verify changes with `docker compose config` and, when behavior or image tags change, `make clean && make start` plus a query against the seeded table.
- Do not add unrelated services or expose additional ports without documenting the reason.

## Adversarial review workflow

Self-review is not sufficient. Before finishing any change:

1. Validate the Compose file with `docker compose config` and run any relevant local verification.
2. Spawn one or more fresh adversarial reviewer subagent(s) with the diff, changed files, and issue context. Ask them to try to break the change: credential exposure, unsafe port binding, destructive Makefile behavior, broken initialization or volume mounts, image-tag/documentation drift, regressions, and missing README updates.
3. Address every finding, or explicitly document why a finding is not applicable or is out of scope.
4. Rerun the relevant validation after making fixes.
5. Do not report the change as complete until the adversarial review is finished and its findings are resolved or documented.

## Contribution checklist

Before submitting a change:

1. Review the diff for unrelated edits, generated files, and local configuration.
2. Confirm documentation matches `docker-compose.yml` and the Makefile.
3. Run `docker compose config`; for behavior or image changes, verify with `make clean && make start` and a seeded-table query.
4. Complete the adversarial review workflow above.
5. Use concise conventional commit messages, such as `docs: add agent instructions` or `chore: update PostgreSQL image`.
6. Reference the relevant GitHub issue in the pull request. External pull requests require approval from `@justinmstuart` under `.github/workflows/require-owner-review.yml`.
