# Troubleshooting

Most first-run problems are one of these. If yours isn't here, search
[existing issues](https://github.com/rhybad/gog-vault/issues), ask in
[Discussions](https://github.com/rhybad/gog-vault/discussions), or
[open a bug report](https://github.com/rhybad/gog-vault/issues/new/choose).

First, always check the logs:

```bash
docker compose ps
docker compose logs --tail=200 api worker web
```

---

### "POSTGRES_PASSWORD / APP_ENCRYPTION_KEY not set" on `up`

The stack refuses to start without the two required values. Edit `.env` and set both
(`APP_ENCRYPTION_KEY` = `openssl rand -base64 32`). See [Configuration](configuration.md).

### Uploading a background image fails with `EROFS: read-only file system`

Your `docker-compose.yml` is from before v0.11.0 and lacks the api's writable `ui/` mount. Add the one
line described in [Updating → When the compose file changes](updating.md#when-the-compose-file-changes).
From v0.12.0 the Settings card shows that line, and `docker compose logs api` says
`Custom background images cannot be saved: /data/archive/ui is read-only`.

### Web UI loads but shows errors / blank, or 502

On **first boot** the `api` container runs database migrations before it's ready — give it a minute.
Watch it become healthy:

```bash
docker compose logs -f api
docker compose ps        # api should be "healthy"
```

If it stays unhealthy, read the `api` logs for the real error (often a database connection or a bad
`DATABASE_URL`/password mismatch).

### `docker compose version` errors / `docker-compose: command not found`

You need **Compose v2** (the `docker compose` subcommand, with a space). Install the Compose plugin —
see [Getting Started](getting-started.md#2-install-docker-skip-if-you-already-have-it).

### Permission denied writing backups

The host folder behind `ARCHIVE_HOST_PATH` must be writable by the user the containers run as (root
unless you set `PUID`/`PGID`). From v0.12.0 `docker compose logs worker` says
`Backups will fail: the archive folder … is not writable (permission denied)` and names the user it
runs as and the folder's owner, and a backup that could not write ends "Failed" with the reason.
`chown` the folder to that user, or remove `PUID`/`PGID`:
[Run as a normal user](configuration.md#run-as-a-normal-user-optional). On a NAS, also give the
container/share write permission.

### `Cannot reach the queue store (Redis/Valkey)`

Also seen as `dependency failed to start: container … redis … is unhealthy` on `docker compose up`.
The `redis` service isn't running. Look at `docker compose ps` and `docker compose logs redis`. If that
log says `Can't handle RDB format version`, the image was switched to Valkey on a volume written by
Redis: see [Redis → Valkey](updating.md#redis--valkey-optional). Syncs, backups and schedules are on
hold until the store is back; from v0.12.0 the app then registers your schedules again by itself.

### The api keeps restarting with a `P1000`, `P1001` or `P3009` error

- **`P1000: Authentication failed against database server`** — `POSTGRES_PASSWORD` in `.env` no longer
  matches the database. It is only applied when the database is first created, so put the old value back.
- **`P1001: Can't reach database server`** — the `db` service isn't running. Look at
  `docker compose ps` and `docker compose logs db` (a full disk is a common cause).
- **`P3009: migrate found failed migrations`** — a database update was interrupted or failed. Don't
  delete anything: restore your copy of the `db` folder if you have one, or open an
  [issue](https://github.com/rhybad/gog-vault/issues) with the lines from `docker compose logs api`.

### `APP_ENCRYPTION_KEY must decode to 32 bytes`

The key in `.env` is cut off or not base64. Put the original back, or create one with
`openssl rand -base64 32` and reconnect your GOG account.

### Can't connect my GOG account / login keeps failing

- Make sure your system clock is roughly correct — large clock skew can confuse token expiry (the app
  tolerates minor skew, but a wildly wrong clock is a problem).
- If you previously connected and it now says **"re-authentication needed,"** just reconnect — the refresh
  token couldn't be renewed.

### Live progress looks frozen behind my reverse proxy

Your proxy is buffering the SSE stream. Disable buffering / raise the timeout on `/api/events` — see
[Reverse proxy](reverse-proxy.md).

### Downloads are slow or stop

GOG throttles per file, and your connection is the ceiling. GOG Vault backs up **one game at a time**
by default (a courtesy to GOG's servers); **Settings → General → Parallel backups** raises that to up
to four. A stalled download usually means GOG-side throttling or a flaky connection. A backup resumes where it left off, so it's safe
to let it run, or stop and retry it later from the game's detail view.

### A backup is flagged corrupt / missing

Use the **Integrity** screen to verify, then **repair** — it re-fetches only the bad/missing pieces. Note
that versions GOG has already removed from your account can't be recovered.

### How do I completely reset?

```bash
docker compose down -v          # removes only the job queue's named volume
rm -rf ./db                      # delete the database (adjust if you changed DB_HOST_PATH)
```

Your `ARCHIVE_HOST_PATH` and `DB_HOST_PATH` are host folders, so `-v` leaves them alone — delete `./db`
yourself for a full reset. Bring it back up with `docker compose up -d` and reconnect GOG.

---

When reporting a bug, please include your `GV_VERSION`, host OS + architecture, and the relevant log
output (redact anything sensitive). See [`../CONTRIBUTING.md`](../CONTRIBUTING.md).
