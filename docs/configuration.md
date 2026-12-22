# Configuration

All configuration is done through environment variables in your **`.env`** file (Docker Compose reads it
automatically). Start from [`.env.example`](../.env.example): `cp .env.example .env`.

Only **two** values are required. Everything else has a sensible default.

## Required

| Variable             | What it does                                                                                                                                                           |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `POSTGRES_PASSWORD`  | Password for the bundled PostgreSQL database. Used only inside the stack — pick any strong value. The stack **refuses to start** without it.                            |
| `APP_ENCRYPTION_KEY` | Base64-encoded **32-byte** key used to encrypt your GOG tokens at rest (AES-256-GCM). Generate with `openssl rand -base64 32`. **Used by both the api and the worker.** |

> **About `APP_ENCRYPTION_KEY`:** changing it invalidates already-stored tokens — no data loss, you'd
> just reconnect your GOG account. Keep it (and `.env`) secret and backed up.

## Image / network

| Variable     | Default  | What it does                                                                            |
| ------------ | -------- | --------------------------------------------------------------------------------------- |
| `GV_VERSION` | `latest` | Which published image tag to run: `latest`, one release (`vX.Y.Z`), or a release line (`vX.Y` gets that line's patch releases only; `vX` gets everything in a major version). |
| `WEB_PORT`   | `8080`   | Host port for the web UI → `http://<your-host>:<WEB_PORT>`. Only this port is published. |

## Storage

| Variable            | Default     | What it does                                                                                                |
| ------------------- | ----------- | ---------------------------------------------------------------------------------------------------------- |
| `ARCHIVE_HOST_PATH` | `./archive` | Host path where **game backups + archived cover/poster/background art** are written. Point at a big disk / NAS share. Created on first run. The worker writes here; the api reads it (read-only) to stream downloads, and writes only to its `ui/` subfolder (the custom background image). |
| `DB_HOST_PATH`      | `./db`      | Host path for the **PostgreSQL data dir** (library metadata + your encrypted GOG tokens). Small but precious — back it up. Created on first run; Postgres stores under a `pgdata/` subdir of it. |

## Database (optional)

| Variable        | Default    | What it does                |
| --------------- | ---------- | --------------------------- |
| `POSTGRES_USER` | `gogvault` | Database user (internal).   |
| `POSTGRES_DB`   | `gogvault` | Database name (internal).   |

## Schedules & time (optional)

| Variable | Default | What it does                                                                                                                                                              |
| -------- | ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `TZ`     | `UTC`   | Timezone (applied to the api + worker) that your **schedule's cron times are interpreted in**. Set your local zone — e.g. `Asia/Seoul`, `America/New_York`, `Europe/Berlin` — so `0 3 * * *` fires at 3 AM your time, not 3 AM UTC. Takes effect on container restart; no rebuild needed. |

> Backups run **one game at a time** by default (a courtesy to GOG's servers). You can raise that to
> up to four under **Settings → General → Parallel backups**; it is an app setting, not a variable.

## Run as a normal user (optional)

| Variable        | Default    | What it does                                                         |
| --------------- | ---------- | -------------------------------------------------------------------- |
| `PUID` / `PGID` | `0` (root) | User and group id the `api` and `worker` containers run as. v0.12.0+ |

By default the `api` and `worker` containers run as root, so the files they write to your archive belong
to root. That works fine and you can leave it. If you'd rather have the files belong to your own user
(needs v0.12.0 or later):

1. Find your ids with `id -u` and `id -g` (often `1000` and `1000`).
2. Stop the stack and hand the **whole archive folder** to that user, including its `ui` subfolder. Use
   your `ARCHIVE_HOST_PATH` if you changed it. Leave the database folder (`db`) alone; Postgres manages
   its own files.

   ```bash
   docker compose down
   sudo mkdir -p ./archive/ui
   sudo chown -R 1000:1000 ./archive
   ```

3. Set both values in `.env`:

   ```bash
   PUID=1000
   PGID=1000
   ```

4. If your `docker-compose.yml` doesn't have them yet (it is from before v0.12.0), add this line to
   both the `api` and the `worker` service, right under `image:` (same indentation):

   ```text
       user: '${PUID:-0}:${PGID:-0}'
   ```

5. Start it again with `docker compose up -d`, and check that it worked:

   ```bash
   docker compose exec api id      # uid=1000(node) gid=1000(node) …
   docker compose exec worker id
   ```

   If this still says `uid=0(root)`, the values never reached the container: the `user:` line from step 4
   is missing from that service, or the two values are not in the `.env` next to your
   `docker-compose.yml`.

If the archive still belongs to root, the app starts but can't write: `docker compose logs worker` says
`Backups will fail: the archive folder … is not writable`, and backups and background image uploads
fail. Run the `chown` from step 2. To go back to root, remove the two values from `.env` and run
`docker compose up -d`.

## Advanced (rarely needed)

| Variable            | Default      | What it does                                                                                                       |
| ------------------- | ------------ | ----------------------------------------------------------------------------------------------------------------- |
| `GOG_CLIENT_ID`     | _(built-in)_ | The GOG Galaxy OAuth client id. This is the **publicly-known constant every GOG tool uses** and is baked in — override only if you have a specific reason. |
| `GOG_CLIENT_SECRET` | _(built-in)_ | Matching client secret (same note as above).                                                                      |

## Where your data lives

- **Your archive** (`ARCHIVE_HOST_PATH`) — the part you care about. Back it up independently.
- **Database** (`DB_HOST_PATH`, default `./db`) — a host folder holding your library metadata and your
  encrypted GOG tokens. Small but precious; back it up.
- **Job queue** (Valkey, a Redis-compatible store) — a Docker **named volume** (`gog-vault_valkey-data`;
  `gog-vault_redis-data` on installs set up with Redis), transient queue/progress state.
- When an update reuses a file name, the old file first moves to `_previous/<date>/` inside that
  game's folder. It is deleted, or kept by your version setting, only after the new file is verified.
  Leave that folder to the app (All files / Reclaim space).

`docker compose down` keeps everything; `docker compose down -v` deletes only the **job queue** named
volume now — your `ARCHIVE_HOST_PATH` and `DB_HOST_PATH` are host folders and are **not** touched by `-v`.
