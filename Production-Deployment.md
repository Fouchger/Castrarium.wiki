# Production Deployment

Castrarium ships as a **single Docker image** containing both the Go API and the compiled Next.js frontend, served on one port. A separate Postgres container holds all data.

## 1. Get the files

You only need the repo's `docker-compose.yml` and `.env.example` — you don't need to build the image yourself; CI publishes it to GHCR on every push to `dev` and `main`.

```powershell
git clone https://github.com/Fouchger/Castrarium.git
cd Castrarium
copy .env.example .env
```

`.env` is only needed if you plan to use the **Downloaders** feature (Gluetun + qBittorrent) — it isn't read by the app's core features at all. See [Downloaders](Downloaders) for what to put in it.

## 2. Pick an image

`docker-compose.yml` as checked in builds the image locally (`build: .`). For a production deploy, point it at the published image instead so you don't need the Go/Node toolchains on your host at all:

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

## 3. Start the stack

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

![Login page](images/login.jpg)

## 4. Environment variables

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

## 5. Reverse proxy / HTTPS

Castrarium doesn't terminate TLS itself. Put it behind a reverse proxy (nginx, Caddy, Traefik, etc.) that forwards to port 5056, and set **Application URL** in Settings → General to the public URL you proxy it at (needed for links in notifications to resolve correctly).

## 6. The Docker socket mount — what it's for and the risk it carries

```yaml
volumes:
  - /var/run/docker.sock:/var/run/docker.sock
  - .:/workspace
```

These two mounts exist **only** to power [Downloaders](Downloaders) (Settings → Downloaders → Up/Stop/Restart/Pull for Gluetun and qBittorrent) — the app shells out to `docker compose` against the same `docker-compose.yml` it's running from, via `internal/dockerctl`.

**This grants the Castrarium container the same control over your Docker host that your own shell user has.** Any admin user of the app (anyone with `PermissionAdmin`) can, through this mechanism, control sibling containers. If you don't use the Downloaders feature and want to avoid this exposure, remove both lines — the rest of the app is unaffected.

## 7. Upgrading

```powershell
docker compose pull
docker compose up -d
```

Migrations run automatically and are safe to re-run; there's no manual migration step. The Postgres volume is untouched by an image upgrade.

## 8. Backups

Everything the app knows is in Postgres (the `castrarium-postgres` named volume) — there's no other state to back up on the host, aside from `.env` if you've configured Downloaders.

```powershell
docker exec castrarium-postgres pg_dump -U castrarium castrarium > backup.sql
```
