# Movies

The Movies module is Castrarium's own Radarr-equivalent: a managed library of movies you want on disk, with quality profiles, missing/upgrade tracking, a release calendar, grab automation into qBittorrent, and import of files you already have. It has no Jellyseerr/Overseerr upstream equivalent — it's new to Castrarium, built alongside [Downloaders](Downloaders).

**It's conceptually distinct from [Discover, Requests & Blocklist](Discover-Requests-and-Blocklist)**, but not fully independent: Requests are the Jellyseerr-style "someone asked for this" flow, while the Movies library is "Castrarium is actively managing this title's file" — and **approving a movie-type request adds it here automatically**, in the background, once at least one Root Folder is registered (see [Discover, Requests & Blocklist](Discover-Requests-and-Blocklist) for the exact conditions). Besides that one path, a title otherwise only enters the Movies library via **Add Movie** or **Library Import**, below.

Movie, quality-profile and queue/history routes require `PermissionAdmin` except read-only library/wanted/calendar/collections views, which only require being logged in.

## How a movie gets a file

1. **Add Movie** (`POST /movies`) — add a TMDB title to the library with a Quality Profile and Root Folder.
2. **Wanted > Missing** — lists every monitored library movie with no file yet. From here you search indexers (see [Indexers](Indexers)) and **Grab** a result.
3. **Grab** (`POST /movies/{id}/grab`) sends the chosen release's download URL to qBittorrent, pre-tagged with the `radarr-download` category (see [Downloaders](Downloaders#qbittorrent-settings) — these categories are pre-seeded on first setup), and logs a `Grabbed` row to History.
4. Once qBittorrent finishes, the file lands under `/data` (shared between the app and qBittorrent containers — see [Production Deployment](Production-Deployment#the-data-volume-the-movies-modules-own-mount)).
5. **Wanted > Cutoff Unmet** lists movies that do have a file, but below their quality profile's cutoff — the same search-and-grab flow re-runs to upgrade them.

Grabbing doesn't yet auto-detect completion by itself in this phase — Queue below reads qBittorrent live, and History is the audit trail of what was sent.

## Quality Profiles

A profile (`GET /qualityprofile`) is just a name plus a **cutoff** quality from the quality ladder. A movie's file quality is parsed from its filename/release title; once it meets or exceeds its profile's cutoff, it drops out of Cutoff Unmet. Assign a movie's profile from the library grid (`PUT /movies/{id}/qualityprofile`) or when adding it.

## Activity: Queue & History

- **Queue** (`GET /queue`) — live, direct from qBittorrent: every in-progress `radarr-download`/`radarr-complete` torrent. There's no separate DB-tracked queue; qBittorrent is the source of truth, so this is always accurate even if Castrarium restarts mid-download.
- **History** (`GET /history`) — every grab logged to the `download_history` table, most recent first: title, quality, which indexer it came from, and when.

## Calendar

Every **monitored** library movie's theatrical/digital release dates, read live from TMDB's cached details (no separate refresh step — it reflects whatever TMDB has right now). Movies with no file yet are visually distinct from ones already downloaded.

## Collections

Every TMDB collection with at least one library movie in it, grouped on the fly from each movie's own cached TMDB details — there's no separate collections table, since TMDB is already the source of truth for what belongs in a collection. Useful for spotting "you have 2 of 3 in this franchise."

## Root Folders

Settings → Root Folders (`/rootfolder`) registers an **in-container path** as a place movies can live — the Radarr equivalent of a Root Folder. The app only ever sees what's actually mounted into its container (see [Production Deployment](Production-Deployment#the-data-volume-the-movies-modules-own-mount)); this page just tells Castrarium "this in-container path is one of your movie homes," it doesn't mount anything itself.

If your movies live on a NAS rather than local disk, `scripts/setup-shared-drive.sh` is an optional helper that mounts an SMB/CIFS share on the **host** first — see the [README](https://github.com/Fouchger/Castrarium#readme) — after which you point `docker-compose.yml`'s `/data` volume at the right host path and register the result here.

## Library Import

For movies you already have on disk (no need to re-download):

1. **Scan** (`GET /libraryimport/scan?rootFolderId=`) lists a Root Folder's immediate subfolders, best-effort matching each one to a TMDB title and guessing its quality from the video file(s) inside. Read-only — it never writes anything.
2. You confirm/correct the matches in the UI.
3. **Import** (`POST /libraryimport`) bulk-adds the confirmed matches to the library with `hasFile: true`. It never moves or renames the file — it stays exactly where it is, same as everywhere else in this module.

## API

See [API Reference](API-Reference) — the `/movies`, `/qualityprofile`, `/wanted/*`, `/queue`, `/history`, `/calendar`, `/collections`, `/rootfolder`, and `/libraryimport` groups.
