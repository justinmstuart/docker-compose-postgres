# Security Policy

## Supported versions

docker-compose-postgres is actively developed. Security fixes land on `main` and ship with the next release where releases exist.

| Version | Supported |
| --- | --- |
| Latest release | ✅ |
| `main` | ✅ |
| Older releases | ❌ |

## Reporting a vulnerability

Please do not open a public issue for security problems. Report privately through GitHub's **Report a vulnerability** form:

<https://github.com/justinmstuart/docker-compose-postgres/security/advisories/new>

Include how you found the issue and, if you can, the exact steps or configuration that triggers it. Expect a response within a few days.

## Scope notes

- This repository provides a local development PostgreSQL container. The port is bound to `127.0.0.1:5432`, and credentials come from the untracked `.env` file.
- Do not commit `.env`, database data under `db-data/`, or production credentials. Use strong, unique credentials even for local development.
