## Summary

<!-- What changed and why. Reference the issue with "Closes #N" when one exists. -->

## Testing

<!-- How you verified the change. CI runs:

make clean && make start
docker compose ps
Connect to 127.0.0.1:5432 and query the seeded `test` table

-->

## Checklist

- [ ] README or Makefile changes were tested with `make clean && make start`.
- [ ] `docker-compose.yml` and `.env` documentation stay in sync.
- [ ] No `.env` file or `db-data/` contents are committed.
