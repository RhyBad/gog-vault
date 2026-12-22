# Using the dashboard

Once the stack is up and you've **connected your GOG account** (see
[Getting Started](getting-started.md)), here's how the day-to-day features work.

> See the [screenshots in the README](../README.md#-screenshots) for what these screens look like.

## Connect & stay connected

- **Connect GOG** signs you in through a guided two-step flow: open the GOG sign-in page and log in,
  then — because that page looks blank and shows no code — **copy its URL from the address bar and
  paste it back**. Tokens are stored **encrypted at rest**.
- Tokens refresh automatically. If a session truly can't be renewed, the UI shows a clear
  **"re-authentication needed"** state — just reconnect. Your GOG username is shown once connected.

## Library

- Sync pulls your owned **games, DLC, and packs**. The **Library** is Plex-style:
  - **Grouped** view shows base games with their DLC/extras nested in each game's detail page.
  - **Flat** view (toggle) lists every product.
  - **Collections** is a separate tab of your GOG packs/bundles, each expandable to what it
    contains. A pack that ships its **own** installer/extras (e.g. a GOTY edition) shows a
    **"Pack files"** tile you can open and back up alongside the bundled games.
- Each cover shows a **backup-status badge** (and live progress while a backup/verify is running).

## Back up

- Pick the titles to archive and start a backup. The worker downloads your installers and bonus content
  into your archive volume.
- **Update detection** flags when GOG has a newer build than your local copy, so you can re-grab it.
- **Scope filters** (per game or globally) let you choose platforms / languages / content types so you
  only download what you want.
- **Parallel backups** (Settings → General) back up several games at once — default **1** (one at a
  time); raise it (up to 4) only on SSD/fast storage, since parallel writes can slow a single disk.
- **Version retention** (Settings → Backup defaults, or per game under Edit contents) decides what
  happens to the installers an update replaces: **Latest only** (default) deletes them once the new
  version is fully backed up and verified; **Keep one previous** and **Keep all** keep them.

## Verify & repair

- The **Integrity** screen checksums your archive against GOG's manifests and shows what's **OK,
  corrupt, or missing**.
- **One-click repair** re-fetches just the bad/missing pieces — including the files a backup that
  was stopped partway never finished — with no full re-download.

## Download (get your files back)

- **Download** is the main button on a backed-up game. It opens a dialog grouped into Game / DLC /
  Bonus content, preselects what fits your device (Windows / macOS / Linux), and downloads everything
  you ticked in one go — no digging through folders.
- A backup that is only partly done (or has a damaged file) can still download its finished items; the
  rest are greyed out with the reason.
- In this app "download" always means archive → your device. Fetching from GOG into the archive is
  called "back up".

## Schedule & notifications

- Set up **automatic syncs/backups** on a schedule under **Settings**, with a run **history** so you can
  see what happened.
- Schedule times run in the container's timezone — set **`TZ`** in `.env` (see
  [Configuration](configuration.md#schedules--time-optional)) so `3 AM` means your local 3 AM, not 3 AM
  UTC. The default is `UTC`.
- **Webhook notifications** can alert you (e.g. to Discord/Slack-style endpoints) on completion or failure.

## Storage insights & activity

- **Storage** shows what is really **on disk**: current backups plus any older versions still stored.
  The trend chart, By type and Largest games split the two, and the parts add up to the total. Files
  of a game whose backup is not complete yet are shown as "Not sorted yet".
- **All files** (a game's **More** menu) lists everything in that game's folder: the current backup,
  older versions, and files not sorted yet. The entry appears when the folder holds more than the
  current backup. You can download the older versions you tick to your device, or delete them once
  the game's backup is complete. A version your retention setting keeps is listed and can be
  downloaded, but is not deleted from there. Files not sorted yet are listed only.
- **Reclaim space** (on the Storage page) lists files left over from older game versions. Nothing is
  pre-selected: tick what you want gone, confirm once, and the result shows up in Activity. A clean-up
  shows its progress and can be stopped; files already deleted stay deleted and the rest stay listed.
  Only fully backed-up games are offered, so files of an unfinished backup are never deleted.
- Runs that added games to your library carry a **"+N new"** chip in Activity; expand one to see them.
- The **Activity** page is your **download manager** plus a full job history:
  - While anything is downloading, a **Queue** appears at the top — the active scheduled run with each
    game's live progress (**Stop** the one downloading, **Remove** the ones still waiting) plus any manual
    backups, and a **Cancel run** button for the whole batch.
  - Below it is your complete **History** of syncs, backups, verifies, and repairs. When nothing is
    downloading, you just see History.
  - A count badge on the **Activity** sidebar item and the **running** pill in the top bar both jump
    straight here.
- During a scheduled backup, every game also shows its status right on its **Library cover** — a live
  progress bar for the one downloading and a **queued** badge for the ones waiting their turn.

## Settings

- **Display language** — English (default) / Korean (more welcome).
- **Theme** — 7 looks (a flat _Classic_ plus six chamfered palettes); your choice follows you across devices.
- **Custom background** — upload an image to sit behind the main content area, with a dim slider so text
  stays readable.
- **Parallel backups** — how many games back up at once (1–4, default 1).
- **Updates** — a daily check for a newer GOG Vault (on by default), plus a **Check now** button.
- **Version retention** — Latest only (default), Keep one previous, or Keep all.
- Schedules, scope defaults, notification webhooks, and connection management all live here.

## Tips

- First sync of a large library takes a while — let it run; progress is live.
- Point `ARCHIVE_HOST_PATH` at storage with room to grow; your archive is the part worth backing up
  independently (keep your own copies — the 3-2-1 rule — as noted in the [README](../README.md)).
