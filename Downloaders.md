# Downloaders

Downloaders lets an admin manage a **Gluetun** VPN client and a **qBittorrent** download client — paired so all of qBittorrent's traffic routes through the VPN tunnel — directly from Castrarium's own UI, without touching the host's command line. This has no Jellyseerr/Overseerr upstream equivalent; it's new to Castrarium.

Everything here requires `PermissionAdmin`.

## How it works

`docker-compose.yml` defines `gluetun` and `qbittorrent` as two extra services, both behind the `downloaders` Compose **profile** — meaning a plain `docker compose up` never starts them. They only start when you click **Up** on one of these two settings pages, which calls into the Go backend's `internal/dockerctl` package, which shells out to `docker compose up -d <service>` against the same `docker-compose.yml` the app itself is running from.

qBittorrent is configured with `network_mode: service:gluetun`, so it has no network of its own — all its traffic, including the WebUI, is published through Gluetun's ports.

> **This requires the app container to have `/var/run/docker.sock` mounted** (see [Production Deployment](Production-Deployment) §6) — meaning any admin of the app effectively has host-level Docker control. Understand that trade-off before enabling this feature on a shared/multi-admin deployment.

## Gluetun (VPN) settings

![Gluetun settings](images/downloaders-gluetun.jpg)

Configure your VPN provider, protocol (OpenVPN or WireGuard, with the matching credential fields shown for whichever you pick), optional server-country filtering, firewall mode, timezone, and log level. Saved values are written straight to the repo's `.env` file — the same file `docker-compose.yml` reads via `env_file:` — so they take effect the next time the container is started/recreated.

The **Status** badge and the **Up / Stop / Restart / Pull Latest Image** buttons reflect and control the real container's state live.

See `.env.example` in the repo for the full list of supported Gluetun variables (provider-specific ones vary — check the [gluetun-wiki](https://github.com/qdm12/gluetun-wiki/tree/main/setup) for your provider).

## qBittorrent settings

![qBittorrent settings](images/downloaders-qbittorrent.jpg)

Configure the container's user/group IDs (so files it writes are owned by your host user, not root), timezone, WebUI port, and torrenting port — plus, as a convenience, a **WebUI Username & Password** pair that's pushed straight into qBittorrent's own WebUI login on startup, so you never have to go hunting for its auto-generated first-boot password separately.

An **Open WebUI** button links straight to the running instance once it's up.

Two further sub-sections, both pre-seeded on first setup so there's nothing to configure before using [Movies](Movies):

- **Advanced** — WebUI-level settings (e.g. connection limits) pushed into qBittorrent's own config, beyond the basics above.
- **Categories** — save-path categories qBittorrent organizes downloads into. The Movies module's Grab action (`POST /movies/{id}/grab`) always tags a release with the `radarr-download` category (and expects a matching `radarr-complete` category once it finishes), so a grabbed release lands in the right place with no extra setup.

> If you change the WebUI or torrenting port here, you also need to update the matching port mapping in `docker-compose.yml` — the settings page writes the *value* qBittorrent uses, but the Docker port **publish** mapping is a separate, static part of the compose file.

## API

See [API Reference](API-Reference) — `/settings/gluetun/*` and `/settings/qbittorrent/*` (including `/qbittorrent/advanced` and `/qbittorrent/categories`) cover get/save config, status, and the `up`/`stop`/`restart`/`pull` actions, all admin-gated. See also [Settings > Docker](Settings#docker) for the cross-container **Update All** action.
