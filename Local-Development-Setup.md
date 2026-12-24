# Local Development Setup

This page covers running Castrarium **outside** the production Docker image, so you get hot-reload on both the Go API and the Next.js frontend. For the git/PR process itself, see [Development Workflow](Development-Workflow).

## Prerequisites

- Go 1.23+
- Node 20+ with [pnpm](https://pnpm.io/) (`corepack enable` is enough — the repo doesn't pin a pnpm version beyond what corepack resolves)
- Docker (for Postgres only — you don't need to build the app image at all for dev)

## 1. Start Postgres

The repo ships a dedicated dev compose file that runs **only Postgres**, published directly on the host so both `go run` and a local Postgres client can reach it:

```powershell
docker compose -f docker-compose.dev.yml up -d
```

This starts Postgres 18 on `localhost:5432` with user/password/db all set to `castrarium`, using its own named volume (separate from the production stack's volume).

## 2. Run the frontend in dev mode

```powershell
cd web
pnpm install
pnpm dev
```

This starts Next.js's own dev server (hot reload, fast refresh) on `http://localhost:3000`.

## 3. Run the Go API, proxying to the Next.js dev server

In a second terminal, from the repo root:

```powershell
$env:NEXT_DEV_URL = "http://localhost:3000"
go run ./cmd/server
```

Setting `NEXT_DEV_URL` is the key switch: instead of spawning its own bundled Next.js server (what happens in the production image, where there's no `web/` dev server to point at), the Go server **reverse-proxies** to whatever's running at that URL. All the default Postgres env vars (`DB_HOST=localhost`, etc., from `internal/config`) already match `docker-compose.dev.yml`, so no further configuration is needed.

Open `http://localhost:5055` — this is the single URL to use; it serves the API directly and proxies everything else to the Next.js dev server on port 3000, so you never hit port 3000 directly in the browser.

On startup, the Go server automatically runs any pending migrations against the dev Postgres instance — there's no separate `migrate` command to remember.

## 4. Creating your first (admin) account in dev

There's no setup wizard and no local-signup endpoint (see [Authentication, Users & Permissions](Authentication-Users-and-Permissions)) — the real flow is "sign in with Plex once, and that account becomes admin." For local development without a real Plex server to hand, the fastest path is to insert a local admin user directly.

First, generate a bcrypt hash for your test password — a disposable Go container is the quickest way, no local Go toolchain needed:

```powershell
docker run --rm golang:1.23-alpine sh -c "
  mkdir -p /work && cd /work &&
  go mod init tmp >/dev/null 2>&1 &&
  go get golang.org/x/crypto@v0.28.0 >/dev/null 2>&1 &&
  cat <<'EOF' > main.go
package main
import (\"fmt\"; \"golang.org/x/crypto/bcrypt\")
func main() {
  h, _ := bcrypt.GenerateFromPassword([]byte(\"YourTestPassword123!\"), bcrypt.DefaultCost)
  fmt.Println(string(h))
}
EOF
  go run main.go
"
```

Then insert the row directly against the dev Postgres container (`docker ps` to find its name):

```powershell
docker exec -i <dev-postgres-container> psql -U castrarium -d castrarium -c "
INSERT INTO \"user\" (email, username, password, user_type, permissions, avatar)
VALUES ('admin@example.test', 'admin', '<bcrypt-hash-from-above>', 2, 2, '');
"
-- user_type 2 = UserTypeLocal, permissions 2 = PermissionAdmin
```

You can then log in with that email/password on the local login form. This is strictly a development convenience — never do this against a production database (see [Authentication, Users & Permissions](Authentication-Users-and-Permissions) for the real, Plex-based bootstrap).

## 5. Running the full production image locally (optional)

If you want to test the actual shipped artifact rather than the dev servers, build and run it exactly as production does — see [Production Deployment](Production-Deployment) and use `docker-compose.yml` instead of `docker-compose.dev.yml`:

```powershell
docker compose build app
docker compose up -d
```

## 6. Testing the Indexers and Downloaders features locally

- **Indexers**: point a test indexer at any real Torznab/Newznab-compatible server you have access to (a private tracker, a Usenet indexer, or your own [Prowlarr](https://github.com/Prowlarr/Prowlarr) instance's per-indexer Torznab endpoints). See [Indexers](Indexers).
- **Downloaders**: `internal/dockerctl` shells out to `docker compose` against the checked-out repo directory, so this only works meaningfully when running the production image with the Docker-socket mount (see [Production Deployment](Production-Deployment) §6) — it isn't exercised by `go run`/`pnpm dev` directly.

## Project structure quick reference

```
cmd/server/          Go entrypoint
internal/            Go packages (one per feature area — applog, auth, blocklist,
                      cache, cardigann, cfsolver, config, db, dockerctl,
                      downloaders, httpapi, indexers, jobs, models, nextjs,
                      notifications, plexapi, plexsync, qbittorrent, ratings,
                      settingsapi, tmdb, tvdb)
internal/db/migrations/  Embedded SQL migrations, run in filename order
web/                  Next.js frontend (pages router), React + TypeScript + Tailwind
web/shared-server/    TypeScript types mirroring the Go structs 1:1
docker-compose.yml        Production stack (app + postgres, + downloaders profile)
docker-compose.dev.yml    Dev stack (postgres only)
Dockerfile                3-stage build: Next.js → Go → runtime
```
