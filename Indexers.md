# Indexers

The Indexers module brings [Prowlarr](https://github.com/Prowlarr/Prowlarr)-style indexer management into Castrarium as a first-party module — a real Go backend plus a Next.js frontend built with Castrarium's own existing UI components, rather than a wrapper around a separate Prowlarr instance. It speaks the **Torznab/Newznab** protocol, the standard most real-world private trackers, Usenet indexers, and even an upstream Prowlarr/Jackett instance's per-indexer endpoints all support.

Everything under Indexers requires `PermissionAdmin`.

## Indexers list

![Indexers list](images/indexers-list.jpg)

Each indexer has: a name, protocol (Torrent or Usenet), base URL, API path (defaults to `/api`), API key, a comma-separated list of Torznab category IDs, a priority (lower sorts first), and an enabled flag.

Click **Add Indexer** to configure a new one:

![Add Indexer modal](images/indexers-add-modal.jpg)

From the list you can also:
- **Test** — calls the indexer's Torznab `caps` endpoint and reports success/failure immediately, logging the attempt to History either way.
- **Edit** — re-opens the same form pre-filled.
- **Delete** — removes the indexer (its history rows go with it).

## Search

The Search tab lets you manually query every **enabled** indexer at once with a free-text query and optional category filter — useful for verifying an indexer actually returns results before relying on it, without needing a separate download client in the loop.

![Search page](images/indexers-search.jpg)

Results from every indexer are merged into one table (title, size, publish date, a direct download link), and if any individual indexer fails to respond, the rest still show their results with a warning banner rather than failing the whole search.

## History

Every test and search attempt — success or failure — is logged, paginated, most-recent first:

![History page](images/indexers-history.jpg)

This is the first place to look when an indexer that used to work stops returning results: the recorded HTTP status/error message (e.g. `indexer returned HTTP 401`) usually tells you immediately whether it's an auth problem, a URL problem, or the indexer itself being down.

## Configuring a real indexer

Point **Base URL** at the indexer's root (for example, a Prowlarr instance's per-indexer Torznab endpoint looks like `http://your-prowlarr-host:9696/<indexer-id>`), fill in the **API Key** the indexer issues you, and leave **API Path** as `/api` unless your indexer documents something different. **Categories** should match the [Torznab category numbers](https://github.com/Prowlarr/Prowlarr/wiki/Usenet-Categories) your downstream use case cares about (e.g. `2000` for Movies, `5000` for TV) — leave it blank to not filter by category at all.

## What this module is (and isn't)

The Indexers module you configure and search above is a generic Torznab/Newznab HTTP client — it does **not** itself scrape sites that don't speak Torznab. If you need that today, run a real Prowlarr instance and point an indexer here at its per-indexer Torznab URLs, as described above.

Separately, `internal/cardigann` is an in-progress, Prowlarr-"Cardigann"-compatible scraping engine with a small catalog of public-tracker definitions (`internal/cardigann/catalog` — 1337x, nyaa, bitsearch, linuxtracker, knaben, rutor, torrentkitty), backed by `internal/cfsolver` (a Cloudflare-challenge solver that drives a headless Firefox through a dedicated `cfsolver` sidecar container — see `docker-compose.yml`) for sites behind Cloudflare. **It isn't wired into any API route or UI yet** — no part of the Indexers module above calls into it — so it's backend infrastructure for a future "built-in public indexer catalog" feature, not something you can use yet.

## API

See [API Reference](API-Reference) — the `/indexer/*` group covers list/create/update/delete, test, search, and history, all admin-gated.
