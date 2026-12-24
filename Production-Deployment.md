# Production Deployment

Castrarium ships as a **single Docker image** containing both the Go API and the compiled Next.js frontend, served on one port. A separate Postgres container holds all data.

## Quick install (Linux)

A single command installs Docker (if needed), pulls the published image, and starts the stack — no git clone, no build toolchain:

```bash
sudo bash -c "$(curl -fsSL https://raw.githubusercontent.com/Fouchger/Castrarium/main/install.sh)"
```

It installs Docker Engine + Compose if missing (via Docker's own `get.docker.com` script), creates `~/castrarium` (for whichever user ran `sudo`, not root's own home — and chowns it to that user once the stack is up), downloads the "pull, don't build" compose file (`docker-compose.release.yml`) pointing at `ghcr.io/fouchger/castrarium`, writes a default `.env` (only used by [Downloaders](Downloaders), only if one doesn't already exist), then runs `docker compose pull && docker compose up -d`. It's safe to re-run — re-running it upgrades the stack and never overwrites an existing `.env`.

> An `npx @fouchger/castrarium-installer@latest` method (same script, for people who'd rather not pipe curl into bash) is built but not yet published to npm — coming soon.

Once it finishes, it prints the URL to open (`http://<host-ip>:5056`) and a link to [Authentication, Users & Permissions](Authentication-Users-and-Permissions) for creating your first account (there's no setup wizard — the first Plex sign-in becomes the admin).

![Login page](images/login.jpg)

Override the defaults with environment variables, e.g. to track `dev` builds or change the port:

```bash
sudo CASTRARIUM_TAG=dev CASTRARIUM_PORT=5056 bash -c "$(curl -fsSL https://raw.githubusercontent.com/Fouchger/Castrarium/main/install.sh)"
```

| Variable | Default | Purpose |
|---|---|---|
| `CASTRARIUM_DIR` | `~/castrarium` (the invoking user's home, not root's) | Where the compose file, `.env`, and `appdata/` (each service's data) live |
| `CASTRARIUM_TAG` | `latest` | Image tag to run — see the table below |
| `CASTRARIUM_PORT` | `5056` | Host port the app is published on |

| Tag | Built from | Use for |
|---|---|---|
| `latest` | `main` | Production — stable releases |
| `dev` | `dev` | Pre-release / testing the latest merged work |
| `<git-sha>` | every push | Pinning to an exact commit |

This only supports Linux (Docker's own convenience script covers Debian, Ubuntu, Fedora, and most other systemd distros — see its own [docs](https://get.docker.com/) if it doesn't cover yours). On anything else, or if you'd rather manage the files yourself, see the manual steps below.

## Manual install (advanced)

### 1. Get the files

You only need the repo's `docker-compose.yml` and `.env.example` — you don't need to build the image yourself; CI publishes it to GHCR on every push to `dev` and `main`.

```powershell
git clone https://github.com/Fouchger/Castrarium.git
cd Castrarium
copy .env.example .env
```

`.env` is only needed if you plan to use the **Downloaders** feature (Gluetun + qBittorrent) — it isn't read by the app's core features at all. See [Downloaders](Downloaders) for what to put in it.

### 2. Pick an image

`docker-compose.yml` as checked in builds the image locally (`build: .`). For a production deploy, point it at the published image instead so you don't need the Go/Node toolchains on your host at all — or just use `docker-compose.release.yml` from the repo root, which already does this (it's what `install.sh` downloads):

```yaml
services:
  app:
    image: ghcr.io/fouchger/castrarium:latest   # or :dev for the latest dev build
    # remove the `build: .` line
```

| Tag | Built from | Use for |
|---|---|---|
| `latest` | `main` | Production — stable releases |
| `dev` | `dev` | Pre-release / testing the latest merged work |
| `<git-sha>` | every push | Pinning to an exact commit |

### 3. Start the stack

```powershell
docker compose up -d
```

This starts:

- **`app`** — the Castrarium container, published on host port **5056** → container port 5055.
- **`postgres`** — Postgres 18, storing its data in `appdata/postgres` (under `CASTRARIUM_DIR`) so it survives container recreation and is easy to find/back up directly.

On first boot, the app automatically:
1. Connects to Postgres and **runs all embedded SQL migrations** (idempotent — safe to restart at any time).
2. Seeds the default Discover sliders.
3. Starts listening on port 5055 (internally), serving the API and reverse-proxying to the Next.js frontend.

Open `http://<your-host>:5056` — you'll land on the login page. See [Authentication, Users & Permissions](Authentication-Users-and-Permissions) for how to create your first account (there is no setup wizard — the very first sign-in is done via Plex and automatically becomes the admin).

## Environment variables

Set these under `app.environment` in `docker-compose.yml` (the checked-in file already sets sensible defaults for everything except `OMDB_API_KEY`):

| Variable | Default | Purpose |
|---|---|---|
| `PORT` | `5055` | Port the Go server listens on inside the container |
| `DB_HOST` | `localhost` | Postgres host — set to `postgres` (the compose service name) |
| `DB_PORT` | `5432` | Postgres port |
| `DB_USER` | `castrarium` | Postgres user |
| `DB_PASS` | `castrarium` | Postgres password — **change this in any internet-facing deployment** |
| `DB_NAME` | `castrarium` | Postgres database name |
| `DB_SSL_MODE` | `disable` | Postgres SSL mode |
| `OMDB_API_KEY` | *(empty)* | Optional — a free key from [omdbapi.com](https://www.omdbapi.com/) enables the IMDb rating badge on movie/TV pages. Everything else works without it. |
| `NEXT_DEV_URL` | *(unset)* | **Development only** — see [Local Development Setup](Local-Development-Setup). Never set this in production; when unset, the production image spawns its own bundled Next.js server. |
| `API_KEY` | *(unset)* | Optional static API key for server-to-server calls (`X-API-Key` header), in addition to the regenerable key shown in Settings → General |

## Reverse proxy / HTTPS

Castrarium doesn't terminate TLS itself. Put it behind a reverse proxy (nginx, Caddy, Traefik, etc.) that forwards to port 5056, and set **Application URL** in Settings → General to the public URL you proxy it at (needed for links in notifications to resolve correctly).

## The `/data` volume — the Movies module's own mount

```yaml
volumes:
  - ${CASTRARIUM_HOST_DIR:-.}/data:/data
```

Unrelated to the Docker socket mount below. This is where the [Movies](Movies) module's downloaded/imported files live, shared between the `app` and `qbittorrent` containers at the same `/data` path so a file qBittorrent finishes writing to is the same file the app sees — needed for Library Import to scan real files and for Grab to complete correctly. Register subfolders of it under Settings → Root Folders once it's mounted (see [Movies > Root Folders](Movies#root-folders)).

If your movies live on a NAS rather than local disk, the repo's `scripts/setup-shared-drive.sh` is an optional helper that mounts an SMB/CIFS share on the **host** at a path you can then point this volume at — see the [README](https://github.com/Fouchger/Castrarium#readme). It only runs on the host; it never touches Docker or this compose file.

## The Docker socket mount — what it's for and the risk it carries

```yaml
volumes:
  - /var/run/docker.sock:/var/run/docker.sock
  - .:/workspace
```

These two mounts exist **only** to power [Downloaders](Downloaders) (Settings → Downloaders → Up/Stop/Restart/Pull for Gluetun and qBittorrent) — the app shells out to `docker compose` against the same `docker-compose.yml` it's running from, via `internal/dockerctl`.

**This grants the Castrarium container the same control over your Docker host that your own shell user has.** Any admin user of the app (anyone with `PermissionAdmin`) can, through this mechanism, control sibling containers. If you don't use the Downloaders feature and want to avoid this exposure, remove both lines — the rest of the app is unaffected.

## Upgrading

Installed via `install.sh`? Just re-run the same command — it pulls the latest image and recreates the stack, and never overwrites your existing `.env`.

Installed manually:

```powershell
docker compose pull
docker compose up -d
```

Migrations run automatically and are safe to re-run; there's no manual migration step. `appdata/` is untouched by an image upgrade.

## Backups

Everything the app knows is in Postgres, under `appdata/postgres` (inside `CASTRARIUM_DIR`, `~/castrarium` by default) — there's no other state to back up on the host, aside from `.env` if you've configured Downloaders. Either back up that folder directly while the stack is stopped, or take a live logical dump:

```powershell
docker exec castrarium-postgres pg_dump -U castrarium castrarium > backup.sql
```

> **Upgrading from an older install?** Versions before [#93](https://github.com/Fouchger/Castrarium/pull/93) used a named Docker volume (`castrarium-postgres`) instead of `appdata/postgres`. Pulling this update starts a **new, empty** database — `pg_dump` from the old container first (command above, it still works against the old volume), then restore into the new one, if you have existing data to keep.
