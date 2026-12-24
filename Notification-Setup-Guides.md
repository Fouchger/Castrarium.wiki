# Notification Setup Guides

Step-by-step walkthroughs for each notification agent on **Settings → Notifications**. For what each field means and what's supported overall, see [Settings](Settings).

Every agent follows the same final two steps: tick **Enable Agent**, pick at least one notification type at the bottom of the page, click **Test**, and if that succeeds, click **Save**. The sections below cover the part that's specific to each service — getting the credential it needs.

## Discord

1. **Get a webhook URL from Discord** (not from Castrarium):
   - Open Discord, go to the server you want notifications in
   - Server Settings → Integrations → Webhooks → **New Webhook**
   - Pick the channel it should post to, name it if you like
   - Click **Copy Webhook URL** — this is the only field that's required
2. **In Castrarium**, go to Settings → Notifications → Discord and fill in:
   - **Webhook URL** — paste what you copied (required)
   - **Enable Agent** — tick this on, or saving won't take effect
   - Everything else (Bot Username, Bot Avatar URL, Role ID, Thread ID, Embed Poster) is optional — leave blank unless you want to customize them
   - Pick which notification types should go to Discord
3. Click **Test** — it should post a test message to that channel. If it succeeds, click **Save**.

If Test fails, the most common causes are: the webhook URL was deleted/regenerated in Discord since you copied it, or no notification types are selected.

## Email

1. **Get your SMTP details** from your email provider. For example, Gmail: host `smtp.gmail.com`, port `587`, encryption "Use STARTTLS if available", and an **app password** (not your normal account password — Gmail and most providers require a separate app-specific password for SMTP).
2. **In Castrarium**, fill in:
   - **Sender Address** — the "From" address recipients will see (required)
   - **SMTP Host** / **SMTP Port** (required)
   - **SMTP Username** / **SMTP Password** — your account's SMTP login (the app password, for Gmail)
   - **Encryption Method** — match what your provider expects; "Use STARTTLS if available" works for most
3. Click **Test**, then **Save**.

If Test fails, double check the app password (a regular account password will usually be rejected) and that the port matches the encryption method (465 for Implicit TLS, 587 for STARTTLS).

## Slack

1. **Create an Incoming Webhook**: go to [api.slack.com/apps](https://api.slack.com/apps), create or pick an app, enable **Incoming Webhooks**, and add a new webhook to your workspace, choosing the channel it should post to.
2. Copy the **Webhook URL** it gives you and paste it into Castrarium's Slack settings.
3. Click **Test**, then **Save**.

## Telegram

1. **Create a bot**: message **@BotFather** on Telegram, send `/newbot`, follow the prompts, and copy the **bot token** it gives you.
2. **Find your Chat ID**: start a chat with your new bot (or add it to a group), then separately message **@get_id_bot** and send `/my_id` to get the numeric Chat ID to notify.
3. **In Castrarium**, fill in:
   - **Bot Authorization Token** (required)
   - **Chat ID** (required)
   - **Bot Username** — optional, lets users also message your bot to configure their own personal notifications
   - **Thread/Topic ID** — only needed if your group chat has topics enabled
4. Click **Test**, then **Save**.

## Gotify

Requires a [Gotify](https://gotify.net/) server you run or have access to.

1. In Gotify's own web UI, go to **Apps → Create Application** to get an **Application Token**.
2. **In Castrarium**, enter that server's **Server URL** and the **Application Token**.
3. Click **Test**, then **Save**.

## ntfy (ntfy.sh)

1. **Pick a topic name** — this is just a channel name, not an account. Anyone who knows the topic name can read it, so pick something hard to guess (e.g. a random string) if the messages are sensitive.
2. Use a public server like `https://ntfy.sh`, or point **Server root URL** at your own self-hosted ntfy instance.
3. **In Castrarium**, enter the **Server root URL** and **Topic**. No username/password or token is needed unless your server requires authentication (ntfy.sh's default public topics don't).
4. Click **Test**, then **Save**. Subscribe to the same topic in the ntfy app or at `https://ntfy.sh/<your-topic>` to receive it.

## Pushbullet

1. Sign in at [pushbullet.com](https://www.pushbullet.com/), go to **Account Settings**, and click **Create Access Token**.
2. **In Castrarium**, paste that token into **Access Token**. **Channel Tag** is optional, only needed if you're pushing to a Pushbullet channel rather than your own devices.
3. Click **Test**, then **Save**.

## Pushover

1. Register an application at [pushover.net/apps/build](https://pushover.net/apps/build) to get an **Application API Token**.
2. Find your **User Key** (30 characters) on your [pushover.net](https://pushover.net/) dashboard — this can also be a Group Key if you want to notify a group.
3. **In Castrarium**, enter the **Application API Token** and **User or Group Key**.
4. Click **Test**, then **Save**.

## Webhook (generic)

Use this when none of the above fit — it posts an HTTP `POST` with a JSON body to any endpoint you choose: your own server, an automation tool (n8n, etc.), or a service's own webhook trigger.

1. **Webhook URL** — where to send the request (required).
2. **Authorization Header** / **Custom Headers** — optional, for endpoints that need authentication.
3. **JSON Payload** — the default template covers the common fields; customize it using the `{{variable}}` placeholders listed on the page (`{{notification_type}}`, `{{subject}}`, `{{message}}`, `{{media_tmdbid}}`, etc.) — these get substituted per notification. **Support URL Variables** (experimental) also allows `{{variables}}` inside the Webhook URL itself.
4. Click **Test**, then **Save**.

## Web Push

No external setup needed on this page — it just needs **Enable Agent** turned on and at least one notification type selected, then **Save**.

Castrarium must be served over **HTTPS** for push to actually work (the warning on the page is not optional — browsers refuse push subscriptions over plain HTTP, `localhost` excepted). Once enabled server-side, each signed-in **user** opts in for themselves from their own Profile → Notifications page — there's no server-wide Test for this one.
