# Authentication, Users & Permissions

## First run: the Setup wizard

A brand-new instance's settings start with `initialized: false`. Every
route redirects to **`/setup`** until that flips — there is no way to
reach `/login` or any other page first. `/setup` walks through:

1. **Choose Server Type** — Plex (the only option this build supports; Jellyfin/Emby are greyed out)
2. **Sign In** — Plex OAuth. This is the same `POST /api/v1/auth/plex` call described below, so whoever completes this step becomes the app's first admin.
3. **Configure Media Server** — pick/confirm the Plex server and which libraries to sync
4. **Configure VPN** — Gluetun/NordVPN (or another supported provider) settings
5. **Configure qBittorrent** — WebUI credentials and ports; can create the container from here
6. **Configure Services** — currently just a notice that Radarr/Sonarr-style download automation isn't part of this build; "Finish Setup" calls `POST /api/v1/settings/initialize`, which sets `initialized: true` and unlocks every other route

Once `initialized` is `true`, it never reverts, and the app behaves as
described below — unauthenticated requests land on `/login` instead of
`/setup`.

![Login page](images/login.jpg)

Two authentication methods are offered, controlled per-deployment by Settings → General:

- **Local login** (`POST /api/v1/auth/local`) — email + password, checked with bcrypt against a locally-created account.
- **Plex OAuth login** (`POST /api/v1/auth/plex`) — a Plex PIN-based OAuth flow; the button reads "Or sign in with {Application Title}."

A toggle switches between the two when both are enabled, matching the look of Jellyseerr/Overseerr's own login screen.

## The very first account — how admin bootstrap actually works

There is no dedicated "create admin" form, even inside the Setup wizard.
The wizard's own "Sign In" step is just the same Plex sign-in described
here:

> **The first time anyone signs in with Plex, if there are zero users in the database, that Plex account is created with full `PermissionAdmin` and becomes the app's admin.**

From then on:
- New Plex sign-ins are checked against the admin's configured Plex server's access list. If **"Allow New Plex Sign-In"** is enabled in settings, previously-unseen accounts with server access are auto-imported using the configured default permission set; otherwise they're rejected.
- **Local accounts can only be created by an existing admin**, from the Users page (`POST /api/v1/user`) — there is no self-service local signup endpoint anywhere in the API.

Sessions are server-side: a `castrarium.sid` cookie (HttpOnly, SameSite=Lax) references a row in the `session` table, refreshed on every authenticated request. `POST /api/v1/auth/logout` deletes that row.

For server-to-server calls, an `X-API-Key` header (matching either the `API_KEY` environment variable or the regenerable key shown in Settings → General) authenticates as a request, defaulting to acting as the main admin (user ID 1) unless an `X-API-User` header names a different user.

## Users

![User list](images/users-list.jpg)

The Users page (`/users`, requires `PermissionManageUsers`) lists every account with their request count, account type (Plex vs. Local), role, and join date. From here an admin can:

- **Create a local user** directly (no invite-email flow — the account exists immediately).
- **Edit** a user's own discover preferences, password, per-channel notification settings, and — critically — their **permission bitmask**, which itself requires `PermissionManageUsers` to view or change on someone else's account.
- **Delete** a user.

## The permission system

Permissions are a single integer bitmask per user (`internal/models/user.go`). `PermissionAdmin` is special: if it's set, every permission check short-circuits to true, regardless of the other bits.

| Permission | Bit value | Grants |
|---|---:|---|
| `None` | 0 | No permissions |
| **`Admin`** | 2 | Everything — overrides all other checks |
| `ManageSettings` | 4 | Change server settings |
| `ManageUsers` | 8 | Create/delete users, edit others' permissions |
| `ManageRequests` | 16 | Approve/decline/manage everyone's requests |
| `Request` | 32 | Submit requests at all |
| `AutoApprove` | 128 | Auto-approve your own requests (any type, non-4K) |
| `AutoApproveMovie` | 256 | Auto-approve your own movie requests |
| `AutoApproveTv` | 512 | Auto-approve your own TV requests |
| `RequestAdvanced` | 8,192 | Access advanced request options |
| `RequestView` | 16,384 | View other users' requests |
| `AutoApprove4k` | 32,768 | Auto-approve your own 4K requests (any type) |
| `AutoApprove4kMovie` | 65,536 | Auto-approve your own 4K movie requests |
| `AutoApprove4kTv` | 131,072 | Auto-approve your own 4K TV requests |
| `RequestMovie` | 262,144 | Request movies |
| `RequestTv` | 524,288 | Request TV |
| `ManageBlocklist` | 268,435,456 | Add/remove blocklist entries |
| `ViewBlocklist` | 1,073,741,824 | View the blocklist (read-only, without edit rights) |

A user's effective permission set is the bitwise OR of whichever of these bits are set on their account — for example, a user with `Request + RequestMovie + AutoApproveMovie` can request movies and have them approved instantly, without needing `ManageRequests`.

## Per-user settings

Each user has their own self-service settings, editable by themselves (or by an admin for the permissions tab):

| Area | Route | Covers |
|---|---|---|
| Main | `/user/{id}/settings/main` | Locale, Discover region, original-language filter, streaming region |
| Password | `/user/{id}/settings/password` | Local account password |
| Permissions | `/user/{id}/settings/permissions` | The bitmask above — **requires `ManageUsers`** to touch another user's |
| Notifications | `/user/{id}/settings/notifications` | Per-channel targets (Discord IDs, Pushbullet/Pushover tokens, Telegram chat ID) and a per-event opt-in/out map — see [Settings](Settings#notifications) |
