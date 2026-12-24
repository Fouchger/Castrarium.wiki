# API Reference

Castrarium serves its entire REST API under `/api/v1`, on the same port as the web UI. Anything that doesn't match `/api/v1/*` falls through to the Next.js frontend (the whole app is reverse-proxied from the single Go server/port).

**Auth key:** `(admin)` = requires `PermissionAdmin`. `(auth)` = requires being logged in, no specific bit. `(perm: X)` = requires the named permission. Unmarked = no authentication required (mostly read-only TMDB proxy endpoints).

See [Authentication, Users & Permissions](Authentication-Users-and-Permissions) for how auth itself works (session cookie vs. `X-API-Key`).

```
GET  /settings/public
GET  /backdrops
GET  /search
(auth) GET  /settings/discover

/settings
  (admin) GET/POST   /main
  (admin) POST       /main/regenerate
  (admin) GET/POST   /tautulli
  (admin) POST       /initialize
  (admin) POST       /discover            POST /discover/add   GET /discover/reset
  (admin) PUT/DELETE /discover/{sliderId}
  (admin) GET  /plex/devices/servers
  (admin) GET/POST   /plex
  (admin) POST /plex/library/sync         PUT /plex/library/{libraryId}
  (admin) GET/POST   /plex/sync
  (admin) GET/PUT    /metadatas           POST /metadatas/test
  (admin) GET  /about   GET /logs
  (admin) GET  /jobs    POST /jobs/{jobId}/run
  (admin) GET  /cache   POST /cache/{cacheId}/flush
  (admin) POST /containers/update-all
  (admin) GET/POST   /gluetun             GET /gluetun/status    POST /gluetun/{action}
  (admin) GET/POST   /qbittorrent         GET /qbittorrent/status  POST /qbittorrent/{action}
  (admin) GET/POST   /qbittorrent/advanced
  (admin) GET/POST   /qbittorrent/categories
  (admin) GET/POST   /dockerhub
  (admin) /notifications/*   (per-channel settings — one sub-path per channel)

/auth
  POST /local   POST /plex   POST /logout
  (auth) GET /me

/user
  (auth) GET /                (perm: ManageUsers) POST /
  (auth) GET /{id}            (perm: ManageUsers) DELETE /{id}
  (auth) GET /{id}/requests
  /{id}/settings
    (auth) GET/POST /main
    (auth) GET/POST /password
    (perm: ManageUsers) GET/POST /permissions
    (auth) GET/POST /notifications

GET /movie/{id}[, /recommendations, /similar, /ratingscombined]
GET /tv/{id}[, /recommendations, /similar, /ratingscombined, /season/{n}]
GET /person/{id}[, /combined_credits]
GET /collection/{id}
GET /genres/{movie,tv}
(auth) GET /regions   (auth) GET /languages
GET /studio/{id}   GET /keyword/{keywordId}
GET /watchproviders/{regions,movies,tv}
/search: GET /keyword   GET /company

/discover
  GET /movies   GET /tv   GET /trending
  GET /genreslider/{movie,tv}
  GET /movies/studio/{studioId}   GET /tv/network/{networkId}
  (auth) GET /watchlist

(auth) GET /media

/watchlist
  (auth) POST /    (auth) DELETE /{tmdbId}

/request
  (auth) GET /count   GET /   POST /   DELETE /{requestId}
  (auth) POST /{requestId}/approve   POST /{requestId}/decline

/blocklist
  (perm: ManageBlocklist OR ViewBlocklist) GET /
  (perm: ManageBlocklist) POST/DELETE /collection/{id}
  (perm: ManageBlocklist) GET /{tmdbId}   POST /   DELETE /{tmdbId}

/indexer   (all admin)
  GET /   POST /   GET /search   GET /history
  GET/PUT/DELETE /{id}   POST /{id}/test

/movies   -- see Movies wiki page
  GET /                         POST /                 (admin)
  (admin) PUT /{id}/monitor     PUT /{id}/qualityprofile
  (admin) POST /{id}/grab       DELETE /{id}
GET /qualityprofile
/wanted
  GET /missing   GET /cutoffunmet
(admin) GET /queue   GET /history
GET /calendar   GET /collections
(admin) /rootfolder: GET /   POST /   DELETE /{id}
(admin) /libraryimport: GET /scan?rootFolderId=   POST /
```

## Authenticating API calls directly

```powershell
curl -H "X-API-Key: <your-key-from-Settings-General>" http://<your-host>:5056/api/v1/settings/public
```

`<your-key-from-Settings-General>` is the regenerable key shown (and regeneratable) on the [Settings](Settings) General page. Requests authenticated this way act as the main admin (user ID 1) by default; add an `X-API-User: <id>` header to act as a different user.

## Database schema reference

The API surface above is backed by these tables (all created by embedded, idempotent SQL migrations run automatically on startup — see [Production Deployment](Production-Deployment)):

| Table | Added in | Holds |
|---|---|---|
| `user` | 0001 | Accounts, auth, per-user preferences & notification targets (0008, 0009) |
| `session` | 0001 | Server-side login sessions |
| `settings` | 0001 | The single server-wide settings row (JSONB) |
| `media` | 0002 | One row per `(media_type, tmdb_id)`, with independent SD/4K status |
| `media_request` | 0002 | One row per request |
| `media_season` | 0003 | Per-season status for TV requests |
| `discover_slider` | 0004 | Configurable Discover page sliders |
| `blocklist` | 0005, 0006 | Blocklisted titles (manual or tag-automated) |
| `watchlist_item` | — | A user's personal watchlist |
| `indexers` | 0010 | Configured Torznab/Newznab indexers |
| `indexer_history` | 0011 | Test/search attempt log per indexer |
| `movie_library` | 0014 | The [Movies](Movies) module's own library — independent of `media`/`media_request` |
| `quality_profile` | 0015 | Named quality profiles (name + cutoff) |
| `download_history` | 0016 | Grab/import events logged against a `movie_library` row |
| `root_folder` | 0017 | Registered in-container paths movies can live under |
