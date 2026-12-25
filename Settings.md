# Settings

All Settings pages require `PermissionAdmin`. There are ten tabs: General, Metadata Providers, Plex, Notifications, Downloaders (Gluetun/qBittorrent — see [Downloaders](Downloaders)), Root Folders (see [Movies](Movies#root-folders)), Docker, Jobs & Cache, Logs, and About.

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

## Plex

Configure the Plex server Castrarium syncs against: pick a server from your Plex account's device list (or enter one manually), then **Sync Libraries** to tell Castrarium which Plex libraries to scan for "already available" status (see [Discover, Requests & Blocklist](Discover-Requests-and-Blocklist)). A sync status/progress indicator and a manual re-sync trigger are both on this page. This is also what the very first Plex sign-in bootstraps against — see [Authentication, Users & Permissions](Authentication-Users-and-Permissions).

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
| Web Push | Browser push notifications — UI only, not yet implemented (see setup guide below) |
| **Webhook** (generic) | Fully templated — see below |

The generic **Webhook** agent is the most flexible: you edit the raw JSON payload template sent on each event, add custom HTTP headers (plus an optional Authorization header), and use `{{placeholder}}` template variables — available both in the payload body and, experimentally, in the webhook URL itself — resolved per-notification:

![Webhook notification settings](images/settings-notifications-webhook.jpg)

Available variables include `{{notification_type}}`, `{{event}}`, `{{subject}}`, `{{message}}`, `{{image}}`, `{{media_type}}`, `{{media_tmdbid}}`, `{{request_id}}`, `{{requestedBy_username}}`, `{{requestedBy_email}}`, `{{notifyuser_username}}`, and `{{notifyuser_email}}`. If the template is left empty, a sensible default JSON payload is sent instead.

Most channels above are configured server-wide here by an admin. Separately, each **user** has their own per-channel targets and a per-event opt-in/out map, editable from their own account settings (see [Authentication, Users & Permissions](Authentication-Users-and-Permissions)) — for example, your own Discord ID or Pushover keys, independent of the server-wide webhook/email setup.

### Setup guide, per channel

Every agent follows the same final two steps: tick **Enable Agent**, pick at least one notification type at the bottom of the page, click **Test**, and if that succeeds, click **Save**. Each agent's own settings page also shows this same guidance inline. Below is the part that's specific to each service — getting the credential it needs.

#### Discord

1. **Get a webhook URL from Discord** (not from Castrarium):
   - Open Discord, go to the server you want notifications in
   - Server Settings → Integrations → Webhooks → **New Webhook**
   - Pick the channel it should post to, name it if you like
   - Click **Copy Webhook URL** — this is the only field that's required
2. **In Castrarium**, go to Settings → Notifications → Discord and fill in:
   - **Webhook URL** — paste what you copied (required)
   - **Enable Agent** — tick this on, or saving won't take effect
   - Everything else (Bot Username, Bot Avatar URL, **Notification Role ID**, Thread ID, Embed Poster) is optional — leave blank unless you want to customize them
   - **Enable Mentions** — tick this if you want the role above actually @mentioned (pinged) rather than just shown
   - Pick which notification types should go to Discord
3. Click **Test** — it should post a test message to that channel. If it succeeds, click **Save**.

If Test fails, the most common causes are: the webhook URL was deleted/regenerated in Discord since you copied it, or no notification types are selected.

#### Email

1. **Get your SMTP details** from your email provider. For example, Gmail: host `smtp.gmail.com`, port `587`, encryption "Use STARTTLS if available", and an **app password** (not your normal account password — Gmail and most providers require a separate app-specific password for SMTP).
2. **In Castrarium**, fill in:
   - **Sender Address** — the "From" address recipients will see (required)
   - **Sender Name** — optional, defaults to the app title if left blank
   - **SMTP Host** / **SMTP Port** (required)
   - **SMTP Username** / **SMTP Password** — your account's SMTP login (the app password, for Gmail)
   - **Encryption Method** — one of **None**, **Use STARTTLS if available** (default), **Always use STARTTLS**, or **Use Implicit TLS**; match what your provider expects — "Use STARTTLS if available" works for most
   - **Require user email** — optional, blocks sending to any user who hasn't set an email address
   - **Allow Self-Signed Certificates** — optional, only needed for a self-hosted mail server with a self-signed cert
3. Click **Test**, then **Save**.

If Test fails, double check the app password (a regular account password will usually be rejected) and that the port matches the encryption method (465 for Implicit TLS, 587 for STARTTLS).

#### Slack

1. **Create an Incoming Webhook**: go to [api.slack.com/apps](https://api.slack.com/apps), create or pick an app, enable **Incoming Webhooks**, and add a new webhook to your workspace, choosing the channel it should post to.
2. Copy the **Webhook URL** it gives you and paste it into Castrarium's Slack settings.
3. Click **Test**, then **Save**.

#### Telegram

1. **Create a bot**: message **@BotFather** on Telegram, send `/newbot`, follow the prompts, and copy the **bot token** it gives you.
2. **Find your Chat ID**: start a chat with your new bot (or add it to a group), then separately message **@get_id_bot** and send `/my_id` to get the numeric Chat ID to notify.
3. **In Castrarium**, fill in:
   - **Bot Authorization Token** (required)
   - **Chat ID** (required)
   - **Bot Username** — optional, lets users also message your bot to configure their own personal notifications
   - **Thread/Topic ID** — only needed if your group chat has topics enabled
   - **Send Silently** — optional, sends notifications with no sound
4. Click **Test**, then **Save**.

#### Gotify

Requires a [Gotify](https://gotify.net/) server you run or have access to.

1. In Gotify's own web UI, go to **Apps → Create Application** to get an **Application Token**.
2. **In Castrarium**, enter that server's **Server URL** and the **Application Token**. **Priority** (a number, default `0`) is optional — higher values are how Gotify clients flag urgency.
3. Click **Test**, then **Save**.

#### ntfy (ntfy.sh)

1. **Pick a topic name** — this is just a channel name, not an account. Anyone who knows the topic name can read it, so pick something hard to guess (e.g. a random string) if the messages are sensitive.
2. Use a public server like `https://ntfy.sh`, or point **Server root URL** at your own self-hosted ntfy instance.
3. **In Castrarium**, enter the **Server root URL** and **Topic**. If your server needs authentication, tick exactly one of the two (mutually exclusive) checkboxes: **Username/Password** (reveals Username + Password fields) or **Access Token**. ntfy.sh's default public topics need neither. **Priority** (Minimum/Low/Default/High/Urgent) is optional.
4. Click **Test**, then **Save**. Subscribe to the same topic in the ntfy app or at `https://ntfy.sh/<your-topic>` to receive it.

#### Pushbullet

1. Sign in at [pushbullet.com](https://www.pushbullet.com/), go to **Account Settings**, and click **Create Access Token**.
2. **In Castrarium**, paste that token into **Access Token**. **Channel Tag** is optional, only needed if you're pushing to a Pushbullet channel rather than your own devices.
3. Click **Test**, then **Save**.

#### Pushover

1. Register an application at [pushover.net/apps/build](https://pushover.net/apps/build) to get an **Application API Token**.
2. Find your **User Key** (30 characters) on your [pushover.net](https://pushover.net/) dashboard — this can also be a Group Key if you want to notify a group.
3. **In Castrarium**, enter the **Application API Token** and **User or Group Key**. **Embed Poster** (optional) attaches the media's poster image to the push; **Notification Sound** is optional too (currently only offers "Device Default").
4. Click **Test**, then **Save**.

#### Webhook (generic)

Use this when none of the above fit — it posts an HTTP `POST` with a JSON body to any endpoint you choose: your own server, an automation tool (n8n, etc.), or a service's own webhook trigger.

1. **Webhook URL** — where to send the request (required).
2. **Authorization Header** — optional, a single header value for endpoints that need a bearer/API token.
3. **Custom Headers** — optional, a repeatable list of arbitrary header name/value pairs (**Add Header** to add more). You can't also add a custom header literally named "Authorization" while the Authorization Header field above is filled in — Castrarium rejects that combination as a conflict.
4. **JSON Payload** — the default template covers the common fields; customize it using the `{{variable}}` placeholders — `{{notification_type}}`, `{{event}}`, `{{subject}}`, `{{message}}`, `{{image}}`, `{{media_type}}`, `{{media_tmdbid}}`, `{{request_id}}`, `{{requestedBy_username}}`, `{{requestedBy_email}}`, `{{notifyuser_username}}`, `{{notifyuser_email}}` — these get substituted per notification. **Support URL Variables** (experimental) also allows `{{variables}}` inside the Webhook URL itself.
5. Click **Test**, then **Save**.

#### Web Push

> [!WARNING]
> **Not implemented in this rewrite.** The toggle, HTTPS warning and per-user opt-in page exist in the UI, but there are no VAPID keys, service worker or push-subscription storage behind them — enabling this agent and testing it will always fail, and no push notifications are actually delivered. The settings below describe the UI as it exists today; it needs real push-delivery support before it does anything.

The page itself just needs **Enable Agent** turned on and at least one notification type selected, then **Save**. **Embed Poster** (optional) is also present, for whenever push delivery is implemented. Castrarium would also need to be served over **HTTPS** for push to work at all once it is (browsers refuse push subscriptions over plain HTTP, `localhost` excepted) — the page's own warning about this is already there, ahead of the feature.

## Docker

A management view of every container the stack defines — `app` and `postgres` included, not just Gluetun/qBittorrent — showing live status and offering per-container actions, plus an **Update All** button that pulls the latest images and recreates every container in one step (`internal/dockerctl`). A separate **Docker Hub** sub-section lets you point image lookups at a different registry/namespace if you're running a fork or a mirrored image. Shares its underlying status/action routes with [Downloaders](Downloaders)'s own Gluetun/qBittorrent controls.

## Jobs & Cache

![Jobs & Cache settings](images/settings-jobs.jpg)

Lists Castrarium's background jobs (the real scheduler behind things like Plex library sync and blocklisted-tag processing) with their schedule and last-run status, plus a **Run Now** button per job. A separate **Cache** section lists in-memory caches (e.g. TMDB responses) with a **Flush** button per cache — useful if cached data looks stale and you don't want to wait for its natural expiry.

## Logs

A structured log viewer backed by `internal/applog` — the same logs the container emits to stdout, filterable and paginated in the UI instead of needing `docker logs`.

## About

Shows the running version (and, if **Version Check** is enabled in General, whether a newer release is available), build info, and links back to the repository and this wiki.

## API

See [API Reference](API-Reference) — `/settings/main`, `/settings/metadatas`, `/settings/plex*`, `/settings/notifications/*`, `/settings/about`, `/settings/logs`, `/settings/jobs*`, `/settings/cache*`, `/settings/containers/update-all`, and `/settings/dockerhub`.
