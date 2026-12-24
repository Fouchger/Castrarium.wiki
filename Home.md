# Castrarium

Castrarium is a from-scratch Go + Next.js rewrite of [Jellyseerr](https://github.com/Jellyseerr/Jellyseerr)/[Overseerr](https://github.com/sct/overseerr) — a media request and discovery manager that sits in front of your Plex server — extended with a Prowlarr-style **Indexers** module and built-in **Downloaders** (Gluetun VPN + qBittorrent) management, all inside one application and one Docker image.

This wiki is the source of truth for workflow, architecture, deployment and setup docs. It's kept up to date as part of the same PR that changes the thing it documents.

## Get started

- **[Production Deployment](Production-Deployment)** — one-line installer (`curl`), plus manual Docker Compose setup, env vars, reverse proxy, backups
- **[Local Development Setup](Local-Development-Setup)** — run the Go API and Next.js frontend locally for development

## Features (A–Z)

- **[Authentication, Users & Permissions](Authentication-Users-and-Permissions)** — Plex/local login, the permission system, user management
- **[Discover, Requests & Blocklist](Discover-Requests-and-Blocklist)** — browsing TMDB, requesting media, approvals, blocklisting titles
- **[Indexers](Indexers)** — the Prowlarr-based Torznab/Newznab indexer module (search, test, history)
- **[Downloaders](Downloaders)** — managing the Gluetun VPN + qBittorrent containers from inside the app
- **[Movies](Movies)** — the Radarr-equivalent library module: quality profiles, missing/upgrade tracking, grab automation, calendar, collections, root folders, library import
- **[Settings](Settings)** — General, Metadata Providers, Notifications (with a step-by-step setup guide per channel), Plex, Docker, Logs, Jobs & Cache, About
- **[API Reference](API-Reference)** — the full REST API surface

## Project process

- [Development Workflow](Development-Workflow) — branching model, PR rules, CI checks, Docker image publishing
- [Project Board](Project-Board) — how issues are tracked and the custom fields used

## Repository

- Code: https://github.com/Fouchger/Castrarium
- Project board: https://github.com/users/Fouchger/projects/11
- Published images: `ghcr.io/fouchger/castrarium:latest` (from `main`), `ghcr.io/fouchger/castrarium:dev` (from `dev`)

Any change affecting workflow, architecture, or setup should update the relevant page here as part of the same PR.
