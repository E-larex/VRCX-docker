# Web development and upstream updates

For contributors working on the Web edition. See [README.md](README.md) for deployment and [RELEASING.md](RELEASING.md) for the maintainer release process.

Most new code lives in `crates/web-server` and `src/platform/web`:

1. Vite's `web` mode replaces Tauri calls, events, file operations, and window APIs with HTTP/SSE/browser adapters. Original UI components and generated bindings remain shared.
2. The web server selects desktop-independent modules from `src-tauri/src/commands` at build time and generates HTTP dispatch, reusing original command implementations, error types, and `AppState`.
3. `runtime-host-desktop` supplies the existing business services. Its `web-host` feature disables local game and overlay services without creating a Tauri application, window, or display server. The original headless CLI remains separate.

Web file selections and host file grants are confined to `web-files` under the active data directory, including grants restored from settings. Background sources are checked before scanning or granting any path. Image-cache downloads retain their separate read-only boundary in `crates/web-server/src/files.rs`; desktop file selections keep upstream behavior.

Use the Node.js/npm versions required by [package.json](package.json), a compatible Rust toolchain, and the Linux development packages for fontconfig and D-Bus (on Debian, `libfontconfig1-dev libdbus-1-dev pkg-config cmake clang`):

```sh
npm ci
npm run build:web
cargo build --locked -p vrcx-0-web
VRCX_WEB_ORIGIN=http://localhost:8080 \
  VRCX_WEB_PASSWORD='synthetic-local-test-password' \
  VRCX_LEGACY_DATA_DIR=./data/legacy \
  target/debug/vrcx-0-web --data-dir ./data
```

For frontend hot reload, run `npm run dev:web` on port 9000. The API proxy preserves the browser Host so LAN Origin validation also works during development. API requests are proxied to `127.0.0.1:8080`; set the backend origin to `http://localhost:9000`. A standalone binary needs a process manager or manual restart after restore/migration exits.

When merging an upstream tag, check the command selection in `crates/web-server/build.rs`, newly added desktop UI entries, and `web-host` guards. Build desktop and web packages separately to prevent Cargo feature unification from enabling `web-host` on the desktop build.

`crates/web-server/commands.json` records the reviewed generated command names, modules, and signatures. Normal Web builds fail if a command is added, removed, moved, or changes signature. After reviewing each difference for desktop dependencies and server file access, run `VRCX_WEB_UPDATE_COMMAND_MANIFEST=1 cargo check --locked -p vrcx-0-web`, inspect the manifest diff, and commit it with the adaptation. Run the normal build again without that variable. Body-only changes still require review; the manifest does not replace it. Handwritten routes and command overrides in `server.rs` remain separately maintained.

```sh
npm run typecheck
npm run lint
npm run build:web
cargo test --locked -p vrcx-0-web
docker compose -f compose.example.yaml -f compose.build.yaml build
```

`Dockerfile.web` uses a pinned [cargo-chef](https://github.com/LukeMathWalker/cargo-chef) version to build Rust dependencies in a separate layer before copying application sources. Source-only edits reuse that layer through the existing Docker/CI layer cache; dependency manifests, the lockfile, Cargo configuration, and toolchain changes invalidate it. The runtime image still contains only the service, static assets, licenses, and runtime system packages.

Automated checks cover website authentication, origin validation, original database commands, desktop capability restrictions, and file access boundaries. Real VRChat account login, two-factor verification, long-running events, and third-party Webhook delivery still require acceptance testing with actual accounts and endpoints.

After building the Web frontend and debug server, run `node scripts/check-web-folders.mjs` to check folder naming, uploads, selection, custom background rendering/downloads, and persistence across a server restart in Chromium. The script starts isolated local services with temporary storage and synthetic website credentials, then removes its test data. Playwright is installed by `npm ci`; install Chromium with `npm exec playwright -- install chromium` (CI adds `--with-deps` for system libraries). `VRCX_TEST_PLAYWRIGHT_MODULE` can specify an external Playwright module and `VRCX_TEST_CHROMIUM` can specify the browser executable. Run the complete browser suite with `npm run test:web:browser` after building the Web frontend and debug server.

Run `node scripts/check-web-auth.mjs` with the same Playwright setup to check passwordless LAN access, plaintext and Argon2id password login, SSE, and the top-left website logout action using synthetic credentials. After building an image, `bash scripts/check-web-lan-image.sh IMAGE` checks both LAN authentication modes, Argon2id `.env` interpolation and login, rejects fixed-origin startup without a password, and verifies persistence across container recreation using an isolated volume.

The Web help menu, settings, login footer, and database-upgrade error dialog omit upstream feedback and community entries. The About dialog identifies `E-larex/VRCX-docker`, credits `Map1en/VRCX-0`, labels the bundled upstream version, and retains project and third-party license access. Desktop builds keep their original entries and About dialog. Run `node scripts/check-web-about.mjs` with the Playwright setup above to check these Web surfaces, stale feedback-tab fallback, localized About content, and license access using isolated data and synthetic website credentials.

## Building the Docker image

From the repository root, copy `compose.example.yaml` to `compose.yaml` and `.env.example` to `.env` for a new deployment. Configure access as described in the [quick start](README.md).

```sh
docker compose -f compose.yaml -f compose.build.yaml build web
docker compose -f compose.yaml -f compose.build.yaml up -d
```

The build override uses `vrcx-0-web:local` for both services. Include both Compose files in subsequent commands for this deployment.

## Continuous integration

[CI](.github/workflows/ci.yml) runs on pushes and pull requests to `master`, and can also be started manually. Frontend formatting, lint, type checking, and tests run on Linux. Changes affecting the Web application, build inputs, deployment, or CI also run Web Rust formatting, Clippy, tests, and the complete browser suite through `.github/actions/check-web-browser`. Rust crate, Cargo, and relevant CI changes additionally check the desktop runtime with default features in a separate job. The Docker job builds the `linux/amd64` image and checks startup, website authentication, origin rejection, and persistence across container recreation with isolated data. Documentation-only changes skip Rust, browser, desktop, and Docker jobs; manual runs execute all checks. CI builds do not publish images; publication follows [RELEASING.md](RELEASING.md).

## Upstream v2.37.0 integration

The Web host uses upstream `v2.37.0` (`f6a8634031615ce3f75fa79f70ea3237a580e662`). The 444 generated commands include batch avatar summaries, cached user lookups and batched telemetry. The batch telemetry command replaces the single-event command. The review also covers 23 signature changes, including asynchronous storage access and local favorite groups identified by ID.

Heart-rate monitoring, OSC output and game launch profile checks require the desktop host. The Web UI omits the annual recap because its preparation, photos and audio depend on desktop services. The Linux image links the D-Bus library required by the shared Bluetooth dependency. It needs no host D-Bus socket or Bluetooth device.

## Previous upstream v2.35.0 integration

The previous baseline was `v2.35.0` (`1b83673ba5d1eac524b62a7a2dd953c31745b99c`). It exposes five new commands: answer an assistant approval request, count recent friend visits across worlds, retrieve instance creation options, and read or set a world rating. The shared assistant runtime handles approval per action. Its two runtime selection commands no longer take `allowWrites`. The world friend visits lookup now runs asynchronously.

Browser zoom stays native, including when the shared settings contain a desktop Ctrl-wheel zoom preference. The Web settings page and settings search omit both desktop zoom controls.

## Previous upstream v2.34.0 integration

The previous baseline was `v2.34.0` (`4229d1072eb25077c7712ca41fe6e1b90f513195`). The generated dispatch adds 17 commands, updates 139 signatures and drops the removed moderation-report deletion command. The additions cover assistant session and choice handling, logger device login, saved credentials, friend bios, realtime retry, group galleries, instance discovery, cosmetics and calendar discovery.

Web commands that use Tauri's managed state receive the same application state as the HTTP request. The privacy lock's device-verification flow uses the shared runtime. Local OSC chatbox, game isolation controls and launching an MCP client installer require a desktop host. Web file grants are confined during runtime assembly, including grants restored at startup.

## Previous upstream v2.33.0 integration

The previous baseline was `v2.33.0` (`2f71c1673bb2ee78015c2b6854c4047cea2ca68c`). The command review covers 23 new commands in the existing `vrchat` selection: five economy reads; group memberships, invite decline, role and permission reads, and role creation/update/deletion; instance names, event links and counts; avatar gallery ordering; group event reads and creation/update/deletion; moderation report reads/deletion; and account standing. These implementations delegate to the shared VRChat request services and fixed VRChat API endpoint. They do not introduce host filesystem, shell, clipboard, local SDK avatar, or desktop window access. Mutating calls act on the signed-in VRChat account when the user invokes the corresponding UI action; integrating them does not execute those actions. Every command request still passes through `require_mutation` for website authentication and origin validation in `crates/web-server/src/server.rs`.

Desktop clipboard, local test avatar, screenshot and overlay command modules remain outside the Web selection. Clipboard image reads use the browser clipboard. Image file reads and size checks use the existing authenticated, confined file endpoint; dropped browser files use the existing upload endpoint. The license generator uses the normal dependency tree of `vrcx-0-web` with the upstream license-text collection format.
