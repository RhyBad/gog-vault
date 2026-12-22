# Updating

> ⚠️ **Beta software — back up before you update.** GOG Vault is pre-release (v0.x). Updates often apply
> **database schema migrations automatically on boot, and migrations only move forward** — there is no
> guaranteed downgrade. Before upgrading (especially across a version that changes the schema):
>
> 1. **Back up your archive** (`ARCHIVE_HOST_PATH`) — your installers + art, the irreplaceable part.
> 2. **Back up the database** (it's a host folder, `DB_HOST_PATH`, default `./db`) so you can roll back
>    if a migration misbehaves:
>    ```bash
>    docker compose stop                 # stop the stack so the copy is consistent
>    tar czf gv-db-backup.tgz -C ./db .  # adjust ./db if you changed DB_HOST_PATH
>    docker compose start
>    ```
>    (Restore by stopping the stack and extracting that archive back into the `DB_HOST_PATH` folder.)
> 3. **Skim the [CHANGELOG](../CHANGELOG.md)** for the versions you're crossing.
> 4. Prefer **pinning `GV_VERSION`** to a known-good tag and upgrading deliberately, rather than tracking
>    `latest`.
>
> If an update goes wrong, the safest path on a hobby project is to **roll back to your last good version
> and restore the matching database backup**, then
> [report the issue](https://github.com/rhybad/gog-vault/issues/new/choose).

## The usual update

```bash
docker compose pull
docker compose up -d
```

`pull` fetches the newest images for your pinned tag; `up -d` recreates only the containers that changed.
Database schema migrations are applied **automatically on boot** — you don't run anything by hand.

## `latest` vs pinning a release

In `.env`:

- `GV_VERSION=latest` — always pull the newest published build on `docker compose pull`. Simplest.
- `GV_VERSION=vX.Y.Z` (for example `v0.11.0`) — pin a specific release and upgrade deliberately by bumping
  the tag. Recommended if you'd rather control exactly when you move versions.
- `GV_VERSION=vX.Y` (for example `v0.11`) — follow one release line: you get its patch releases (bug and
  security fixes) on `docker compose pull`, but not the next minor version. `vX` follows everything
  within a major version. Available from v0.11.0.

After changing `GV_VERSION`, run the two commands above.

## When the compose file changes

`docker compose pull` updates the images, never your `docker-compose.yml`. A release that changes the
compose file says so at the top of its notes. So far:

- **v0.11.0** added one line that background image uploads need (below).
- **v0.12.0** needs no change. It offers two optional ones: [Redis → Valkey](#redis--valkey-optional)
  and [Run as a normal user](configuration.md#run-as-a-normal-user-optional).

When something does not work because your compose file is missing a change, the app says so: from
v0.12.0 `docker compose logs api` (or `worker`) names the cause and the line to change.

**v0.11.0 — writable `ui/` folder for the custom background.** The api mounts your archive read-only,
so on a compose file from before v0.11.0, uploading a background image (Settings → General) fails with
`EROFS: read-only file system`. From v0.12.0 the Settings card shows the line to add. To fix it:

```bash
mkdir -p archive/ui        # or ui/ under your ARCHIVE_HOST_PATH, so the folder is yours, not root's
```

Then add one line to the `api` service's `volumes:`, right under the existing `…:/data/archive:ro`
line (same indentation), and run `docker compose up -d`:

```text
      - ${ARCHIVE_HOST_PATH:-./archive}:/data/archive:ro
      - ${ARCHIVE_HOST_PATH:-./archive}/ui:/data/archive/ui   # ← add this line
```

Only the `ui/` subfolder becomes writable; game files stay read-only to the api.

If you never edited your compose file you can also download the current
[`docker-compose.yml`](../docker-compose.yml) again. Since v0.12.0 that file uses Valkey with a new
volume name, so taking it also empties the job queue: do it while nothing is running or queued, as
described next.

### Redis → Valkey (optional)

**You don't have to do anything: your existing `docker-compose.yml` keeps working, with Redis, on new
GOG Vault versions.** From v0.12.0, new installs use [Valkey](https://valkey.io), the open-source
Redis-compatible fork, because its image has fewer known security findings.

If you want to switch an existing install:

1. Wait until Activity shows nothing running or queued (backups, verifies, clean-ups). The switch
   empties the queue: a job caught by it never finishes and has to be stopped in Activity. Your
   schedules, history and settings are kept (they live in the database).
2. In `docker-compose.yml`, change these lines of the `redis` service together. The image and the
   volume name (it appears twice) are the ones that matter; leave the service name `redis` as it is:

   ```text
     redis:
       image: valkey/valkey:8-alpine                        # was redis:7-alpine
       command: ['valkey-server', '--appendonly', 'yes']    # was redis-server
       volumes:
         - valkey-data:/data                                # was redis-data:/data
       healthcheck:
         test: ['CMD', 'valkey-cli', 'ping']                # was redis-cli

   volumes:
     valkey-data:                                           # was redis-data:
   ```

3. Apply it:

   ```bash
   docker compose up -d
   ```

   Only the queue store is replaced. From v0.12.0 the app notices the new, empty store and registers
   your schedules again by itself (`docker compose logs api` shows `reconciled N enabled
schedule(s)`). On an older app version, also run `docker compose restart api`.

> **Never change the image alone.** Valkey 8 can't open data written by Redis 7.4: the container keeps
> restarting with `Can't handle RDB format version 12` and the app stays down. If that happened, put
> `redis:7-alpine` back (your data is untouched) or rename the volume as above.

Once everything works, `docker volume rm gog-vault_redis-data` removes the old, unused volume.

## What v0.11.0 changes about old versions

From v0.11.0, once a game update is fully backed up and verified, GOG Vault **deletes the installer
files that update replaced**. The default is **Latest only**. If you want to keep older installers,
set **Settings → Backup defaults → Version retention policy** (or a single game's under Edit contents)
to _Keep one previous_ or _Keep all_ before the next update runs. Files that were already left over
from earlier versions are never deleted automatically — review them under **Storage → Reclaim space**.

## Check what's new

See the **[CHANGELOG](../CHANGELOG.md)** and the
[Releases page](https://github.com/rhybad/gog-vault/releases) before upgrading.

## Roll back

Pin `GV_VERSION` to the previous release tag and `docker compose pull && docker compose up -d`.

> ⚠️ **Downgrades aren't guaranteed to be safe** if a newer version applied a database migration — schema
> changes generally only move forward. Roll back promptly if you hit a problem right after upgrading, and
> if you keep your own database backups, restore a matching one. For a hobby project, the safest path is
> to **report the issue** and stay on the last good version until it's sorted.

## Tidy up old images (optional)

```bash
docker image prune
```

Removes dangling images left behind by upgrades. Your data is untouched.
