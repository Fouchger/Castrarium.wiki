# Production Deployment

Castrarium ships as a **single Docker image** containing both the Go API and the compiled Next.js frontend, served on one port. A separate Postgres container holds all data.

## Quick install (Linux)

A single command installs Docker (if needed), pulls the published image, and starts the stack — no git clone, no build toolchain:

```bash
sudo bash -c "$(curl -fsSL https://raw.githubusercontent.com/Fouchger/Castrarium/main/install.sh)"
```

Prefer npm? Same script, run via `npx` — this needs Node.js/npm installed first (the curl method above doesn't):

<details>
<summary>Install Node.js/npm first, if you don't already have it</summary>

**Ubuntu/Debian:**
```bash
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt-get install -y nodejs
```

**Fedora:**
```bash
curl -fsSL https://rpm.nodesource.com/setup_lts.x | sudo -E bash -
sudo dnf install -y nodejs
```

**RHEL/Rocky Linux:**
```bash
curl -fsSL https://rpm.nodesource.com/setup_lts.x | sudo -E bash -
sudo yum install -y nodejs
```

**Arch Linux:**
```bash
sudo pacman -S nodejs npm
```

</details>

```bash
sudo npx @fouchger/castrarium-installer@latest
```

Both methods do the same thing: install Docker Engine + Compose if missing (via Docker's own `get.docker.com` script), create `/opt/castrarium`, download the "pull, don't build" compose file (`docker-compose.release.yml`) pointing at `ghcr.io/fouchger/castrarium`, write a default `.env` (only used by [Downloaders](Downloaders), only if one doesn't already exist), then `docker compose pull && docker compose up -d`. It's safe to re-run — re-running it upgrades the stack and never overwrites an existing `.env`.

Once it finishes, it prints the URL to open (`http://<host-ip>:5056`) and a link to [Authentication, Users & Permissions](Authentication-Users-and-Permissions) for creating your first account (there's no setup wizard — the first Plex sign-in becomes the admin).

![Login page](images/login.jpg)

Override the defaults with environment variables, e.g. to track `dev` builds or change the port:

```bash
sudo CASTRARIUM_TAG=dev CASTRARIUM_PORT=5056 bash -c "$(curl -fsSL https://raw.githubusercontent.com/Fouchger/Castrarium/main/install.sh)"
```

| Variable | Default | Purpose |
|---|---|---|
| `CASTRARIUM_DIR` | `/opt/castrarium` | Where the compose file, `.env`, and (if you use it) named volumes live |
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
- **`postgres`** — Postgres 18, with a named volume (`castrarium-postgres`) so data survives container recreation.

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

## The Docker socket mount — what it's for and the risk it carries

```yaml
volumes:
  - /var/run/docker.sock:/var/run/docker.sock
  - .:/workspace
```

These two mounts exist **only** to power [Downloaders](Downloaders) (Settings → Downloaders → Up/Stop/Restart/Pull for Gluetun and qBittorrent) — the app shells out to `docker compose` against the same `docker-compose.yml` it's running from, via `internal/dockerctl`.

**This grants the Castrarium container the same control over your Docker host that your own shell user has.** Any admin user of the app (anyone with `PermissionAdmin`) can, through this mechanism, control sibling containers. If you don't use the Downloaders feature and want to avoid this exposure, remove both lines — the rest of the app is unaffected.

## Upgrading

Installed via `install.sh` or `npx`? Just re-run the same command — it pulls the latest image and recreates the stack, and never overwrites your existing `.env`.

Installed manually:

```powershell
docker compose pull
docker compose up -d
```

Migrations run automatically and are safe to re-run; there's no manual migration step. The Postgres volume is untouched by an image upgrade.

## Backups

Everything the app knows is in Postgres (the `castrarium-postgres` named volume) — there's no other state to back up on the host, aside from `.env` if you've configured Downloaders.

```powershell
docker exec castrarium-postgres pg_dump -U castrarium castrarium > backup.sql
```
