# Deployment and operation

[Quick start](../README.md)

## HTTPS

In the copied `.env`, set `VRCX_WEB_ORIGIN` to the public HTTPS address and choose a separate website password of at least 12 characters. Keep `VRCX_WEB_LAN_MODE=0` and `VRCX_WEB_LISTEN=127.0.0.1` when using Nginx on the host.

The default bind address is `127.0.0.1:8080`. `VRCX_WEB_ORIGIN` must exactly match the browser's scheme, hostname, and port, without a subpath. Sign in to the website first, then use the original interface to sign in to VRChat and complete two-factor verification. Saved credentials and automatic login continue to use upstream behavior; server startup attempts to restore the saved VRChat session.

The application serves HTTP; Nginx handles the HTTPS certificate and HTTP-to-HTTPS redirect. Add [the Nginx configuration snippet](../deploy/nginx.web.conf) to the HTTPS `server` block for your domain. Disable proxy buffering for the SSE event stream. If Nginx also runs in Docker, attach both services to a shared network and use `web:8080` as the proxy target.

For local testing on the server itself, `VRCX_WEB_ORIGIN=http://localhost:8080` also works when the browser uses exactly that address. HTTPS mode uses a Secure session cookie.

## Website password configuration

`VRCX_WEB_PASSWORD` accepts either a plaintext password or a complete Argon2id v19 PHC hash. Generate the hash with an external Argon2id tool using a fresh random salt and a password of at least 12 characters; for example, use memory `19456` KiB, iterations `2`, and parallelism `1`. Copy the entire PHC output, including its algorithm, version, parameters, salt, and digest. No separate salt setting or built-in generation command is needed. The server cannot determine the original password length from a hash.

In `.env`, enclose the hash in **single quotes** so Docker Compose preserves every `$`. This illustrates the format only; replace it with the complete output from your tool:

```dotenv
VRCX_WEB_PASSWORD='$argon2id$v=19$m=19456,t=2,p=1$SALT_BASE64$HASH_BASE64'
```

Continue entering the original password in the browser. Values beginning with `$argon2` are reserved for hashes: malformed hashes, unsupported algorithms, and unsupported versions prevent startup instead of falling back to plaintext or passwordless access. Other nonempty values are plaintext passwords. Both formats require website login in LAN mode too.

To rotate a hashed password, generate a fresh hash and follow the password-change procedure below.

## LAN access over HTTP

A domain, certificate, and Nginx are not required for LAN mode. Set:

```dotenv
VRCX_WEB_LAN_MODE=1
VRCX_WEB_LISTEN=0.0.0.0
VRCX_WEB_PORT=8080
```

Run `docker compose pull` and `docker compose up -d`, then open `http://192.168.1.10:8080`, replacing the IP with your server's LAN address.

To allow direct access without website login, leave `VRCX_WEB_PASSWORD` empty or unset. This is permitted only when `VRCX_WEB_LAN_MODE=1`; a configured password still requires login and must contain at least 12 characters. Anyone who can reach the supported LAN address can use the shared application in passwordless mode. VRChat account login remains separate.

LAN mode ignores `VRCX_WEB_ORIGIN` and checks that the request Origin matches Host. Private IPv4, IPv6 ULA, link-local and loopback IPs, and `localhost` are supported. Ordinary domain names use the fixed-origin mode. Browser clipboard features may be restricted over HTTP.

To return to the default deployment, configure a website password, set `VRCX_WEB_LAN_MODE=0`, `VRCX_WEB_LISTEN=127.0.0.1`, and your actual HTTPS origin.

## Data and backups

Compose stores databases, VRChat sessions, settings, image cache, uploaded/exported files, and backups in **`./data`**. Rebuilding a container preserves this directory. The one-shot `init-data` service initializes its permissions; a successful exit is normal. The web service runs as UID/GID `10001:10001`.

The original credential encryption relies on `./data/.machine-id`; include it when backing up or moving the complete directory. Do not share one data directory between running instances. `.env` and `./data` are excluded from Git, and real credentials/data are excluded from the Docker build context.

Browser upload/download replaces native file dialogs. Manual exports are downloaded and also retained in `./data/web-files`. The per-request upload limit is 256 MiB, matching the Nginx example. The folder picker browses subfolders within `./data/web-files`. Select an existing folder, create a named folder, or upload a local folder with an editable destination name. New folders are created directly under the currently displayed directory; existing names are rejected without overwriting or merging. Uploads preserve file structure but are copies, with no ongoing synchronization to the local folder. Empty local folders cannot be uploaded. Automatic backups write to the selected server folder; opening it lists downloadable files.

The original migration interface can upload a VRCX directory containing `VRCX.sqlite3` and related databases/settings into `./data/legacy`. Alternatively, place readable source data there before the first startup. Restore VRCX-0 `.vrcx0backup` files through the existing restore interface. If migration or restoration requires a restart, the server exits and Compose starts it again; sign back into the website afterwards.

For a full instance backup, run `docker compose stop web`, copy the entire `./data` directory including hidden files, then run `docker compose start web`. Restore with ownership `10001:10001`. Backups contain account sessions and settings and should be protected like the website password.

## Features and background operation

To use the optional AI features, configure a provider.

- Keep upstream server-side features: friend status, social history, favorites, worlds, avatars, groups, invitations, notifications, filters, notes, tags, and statistics.
- Reuse the original interface and services for Webhooks, remote logger integration, translation, and optional AI providers. Third-party integrations require their own configuration. Webhooks are sent by the server while the browser is closed.
- Closing a browser, losing the connection, or choosing “Quit VRCX-0” in the top-left menu keeps VRChat and collection running. Explicitly logging out of VRChat ends the VRChat session.
- Local game process monitoring, game log collection, screenshot monitoring, and VR Overlay are disabled. Desktop-specific controls such as the tray, window controls, autostart, desktop notifications, and Discord RPC are hidden.
- No new age-based history deletion is added. Existing maintenance and backup retention settings still follow upstream behavior.
- Original polling defaults are retained: realtime status primarily uses VRChat events; friend/favorite baselines normally refresh hourly and the current user every 5 minutes. **Bio scanning is off by default**. When enabled, it processes one candidate every 3 seconds, with at least 12 hours between scans of the same user. Authentication, upstream scheduling, and rate limits still apply.

With a website password configured, website sessions last up to 7 days and are cleared on server restart; persisted VRChat sessions are separate. To change the website password, edit `.env` and run `docker compose up -d --force-recreate web`. The website password screen follows the system light/dark theme. The top-left “Quit VRCX-0” item signs out only the current website session; it is hidden in passwordless mode. There is no separate website logout button in the title bar.

## Pinning an image or rolling back

Choose a published version from the [GHCR image tags](https://github.com/E-larex/VRCX-docker/pkgs/container/vrcx-docker). In `.env`, set `VRCX_WEB_IMAGE` to the full image name with that tag. Run `docker compose pull` and `docker compose up -d` to apply it to both services. If the older version cannot read the current database, restore the complete backup taken before the update.

[Build the Docker image from source](../DEVELOPMENT.md#building-the-docker-image)
