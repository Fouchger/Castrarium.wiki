# Settings

All Settings pages require `PermissionAdmin`. There are three tabs: General, Metadata Providers, and Notifications.

## General

![General settings](images/settings-general.jpg)

| Field | Purpose |
|---|---|
| API Key | Regenerable key for `X-API-Key` server-to-server authentication |
| Application Title | Shown in the header, page titles, and the Plex-login button's label |
| Application URL | The public URL you deploy behind — used so links in notifications resolve correctly |
| Enable Image Caching *(Experimental)* | Caches externally-sourced (TMDB) images locally — needs real disk space |
| Display Language | UI locale |
| **Theme** | Dark / Light / Auto — a **local addition**, no Jellyseerr/Overseerr upstream equivalent (see [Indexers](Indexers) background — this shipped alongside that module). "Auto" follows the browser/OS preference. As of this writing only the base page chrome has a light-mode style pass; most components remain dark-styled regardless of this setting (tracked as a follow-up). |
| **Color-Impaired Mode** | A **local addition** intended to remap color-coded status indicators (ported from Prowlarr's own UI settings) for users who have difficulty distinguishing them. The setting persists and the CSS hook exists; the actual color remapping is tracked as a follow-up and isn't implemented yet. |
| Discover Region | Default region filter for Discover |
| Hide Available / Blocklisted / Requested Media | Filters applied to the Discover pages |
| Allow Partial Series Requests | Lets users request specific seasons of a show rather than only the whole series |
| Allow Special Episodes Requests | Includes season-0/specials in what can be requested |
| YouTube URL | Base URL for a self-hosted YouTube instance, if trailers should link there instead of youtube.com |
| Version Check | Automatically checks GitHub for newer Castrarium releases |

## Metadata Providers

![Metadata Providers settings](images/settings-metadata.jpg)

Movies are always sourced from TMDB — there's no alternative provider for movies. For **TV** and **Anime** specifically, you can choose between:

- **The Movie Database (TMDB)** — the default
- **TheTVDB** — backed by a real TheTVDB API v4 client (`internal/tvdb`)

Use **Test** to verify connectivity/credentials for whichever provider(s) you've selected before saving.

## Notifications

![Email notification settings](images/settings-notifications-email.jpg)

Nine notification channels are supported, each independently enabled and configured:

| Channel | Notes |
|---|---|
| Email | Full SMTP client — Implicit TLS, no-TLS, or STARTTLS-required (fails closed rather than silently falling back to plaintext); optional self-signed cert allowance |
| Discord | Webhook URL, optional role-mention, optional thread targeting |
| Slack | Simple incoming-webhook integration |
| Telegram | Bot-API based |
| Pushbullet | Per-user access token |
| Pushover | Per-user application token, user key, and sound |
| Gotify | Self-hosted push |
| ntfy.sh | Self-hosted push |
| Web Push | Browser push notifications |
| **Webhook** (generic) | Fully templated — see below |

The generic **Webhook** agent is the most flexible: you edit the raw JSON payload template sent on each event, add custom HTTP headers (plus an optional Authorization header), and use `{{placeholder}}` template variables — available both in the payload body and, experimentally, in the webhook URL itself — resolved per-notification:

![Webhook notification settings](images/settings-notifications-webhook.jpg)

Available variables include `{{notification_type}}`, `{{event}}`, `{{subject}}`, `{{message}}`, `{{image}}`, `{{media_type}}`, `{{media_tmdbid}}`, `{{request_id}}`, `{{requestedBy_username}}`, `{{requestedBy_email}}`, `{{notifyuser_username}}`, and `{{notifyuser_email}}`. If the template is left empty, a sensible default JSON payload is sent instead.

Most channels above are configured server-wide here by an admin. Separately, each **user** has their own per-channel targets and a per-event opt-in/out map, editable from their own account settings (see [Authentication, Users & Permissions](Authentication-Users-and-Permissions)) — for example, your own Discord ID or Pushover keys, independent of the server-wide webhook/email setup.

For a step-by-step walkthrough of setting up any specific channel — where to get its webhook URL/token and which field it goes in — see **[Notification Setup Guides](Notification-Setup-Guides)**. Each agent's own settings page also shows this same guidance inline.

## API

See [API Reference](API-Reference) — `/settings/main`, `/settings/metadatas`, and `/settings/notifications/*`.
