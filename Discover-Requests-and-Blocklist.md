# Discover, Requests & Blocklist

These are Castrarium's core, Jellyseerr/Overseerr-style features: browse what's on TMDB, request what you want, have it approved, and keep unwanted titles off the board for everyone.

> This is the *request* flow — "someone asked for this," distinct from the [Movies](Movies) library module's "Castrarium is actively managing this title's file." They're not fully independent, though: **approving a movie-type request also adds it to the Movies library in the background**, using the default Quality Profile and the first registered Root Folder (`internal/httpapi/movies_handlers.go`, `addApprovedMovieToLibrary`) — as long as at least one Root Folder is already registered (`Settings → Root Folders`, or the Setup wizard's qBittorrent/Services steps don't set one up, so a fresh instance needs one added manually first). If no Root Folder exists yet, this step silently no-ops (logged as a warning) and the approval itself still succeeds — the request just doesn't reach the library until a Root Folder is added and the title is added some other way (Add Movie, Library Import). TV-type requests are never affected; there's no equivalent background add for series.

## Discover

![Discover page](images/discover.jpg)

The Discover page and its Movies/Series sub-pages are fully backed by [TMDB](https://www.themoviedb.org/) — trending titles, popularity-sorted browsing, genre sliders, studio and network browsing, and search, with no local media-library scan involved in populating this data.

![Movies browse page](images/movies.jpg)

Separately, if a Plex server is configured in Settings, Castrarium syncs your Plex libraries in the background so it knows which TMDB titles you **already have** — this is what powers the "Available" badge and the "Hide Available Media" setting.

## Requesting media

Clicking a title shows a **Request** button (gated by the `Request` permission, plus `RequestMovie`/`RequestTv` for the specific media type). Confirming shows whether the request will be auto-approved for you, based on your `AutoApprove*` permissions:

![Request confirmation modal](images/request-modal.jpg)

Each request is its own row — the same title can be requested more than once (for example, a standard request and a separate 4K request). A request's status moves through:

`Pending` → `Approved` → `Completed` (or `Declined` / `Failed`)

TV requests can additionally track **per-season** status independently of the show's overall status, and (where enabled) partial-series and special-episode requests are supported as their own settings.

## Managing requests

![Requests page](images/requests.jpg)

The Requests page lists every request (filterable by media type and status), and shows who requested it and who last modified it (e.g. who approved it). Anyone with `ManageRequests` can approve, decline, or delete any request; everyone else sees (and can delete) only their own, plus anyone else's if they also hold `RequestView`.

## Blocklist

![Blocklist page](images/blocklist.jpg)

The blocklist keeps a title permanently off Discover and out of requests for the whole server. Entries are created two ways:

1. **Manually** — an admin (`ManageBlocklist`) blocklists a single title, or an entire TMDB **collection** at once (every title in a franchise in one action).
2. **Automatically**, via "Process Blocklisted Tags" — a comma-delimited list of TMDB keyword IDs and a limit, configured in Settings → General, scoped by region/language, that blocklists matching titles without manual intervention.

`ViewBlocklist` grants read-only access to the list without the ability to change it — useful for a moderator role that needs visibility but not edit rights.

## Where this lives in the API

See [API Reference](API-Reference) for the full route list; the relevant groups are `/discover/*`, `/movie|tv|person|collection/*`, `/request/*`, and `/blocklist/*`.
