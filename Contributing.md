# Contributing / Developer Guide

This is Luma's developer hub - dev environment setup, where everything lives in the codebase, and a deep-dive into each system for anyone extending Luma itself. If you just want to *use* Luma, the rest of the wiki (starting with [Home](Home)) is what you want instead; every other page links back here for the one or two things that need a rebuild or a PR.

### Contents

- [Dev environment setup](#dev-environment-setup)
- [Before opening a PR](#before-opening-a-pr)
- [Where things live](#where-things-live)
- [How settings apply without a restart](#how-settings-apply-without-a-restart)
- [Adding a search engine](#adding-a-search-engine)
- [Publishing a theme to the marketplace](#publishing-a-theme-to-the-marketplace)
- [Publishing a plugin to the marketplace](#publishing-a-plugin-to-the-marketplace)
- [Contributing a translation back](#contributing-a-translation-back)
- [Logging from code](#logging-from-code)
- [How the first-run install step works](#how-the-first-run-install-step-works)
- [How releases and the in-app updater work](#how-releases-and-the-in-app-updater-work)
- [Marketplace internals](#marketplace-internals)
- [Reporting bugs and requesting features](#reporting-bugs-and-requesting-features)

## Dev environment setup

You'll need:

- [Rust](https://rustup.rs) (stable)
- Node.js 18+ (only used to run the Tauri CLI - the app itself has no JS runtime dependency; the frontend is plain `<script>` tags, not a bundled build)
- On Linux, the platform packages from Tauri's [prerequisites guide](https://tauri.app/start/prerequisites/): `libwebkit2gtk-4.1-dev`, `libgtk-3-dev`, `libayatana-appindicator3-dev`, `librsvg2-dev`, `build-essential`

```bash
git clone https://github.com/LegacyHeaven/luma.git
cd luma
npm install
npm run dev     # run with hot reload
npm run build   # produce a release binary at src-tauri/target/release/luma
```

`npm run build` runs `cargo build --release` under the hood via the Tauri CLI. There's no installer-bundling step configured (`bundle.active` is `false` in `tauri.conf.json`), so the output is a single binary you run directly - the same thing the [Releases page](../../releases) ships, and the same thing [[Installation]] walks end users through.

## Before opening a PR

```bash
cd src-tauri
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo build --release
```

CI (`.github/workflows/ci.yml`) runs the same checks on every push and PR to `main`, plus a smoke test on the bang-parsing engine - so a passing local run is a good predictor of a green PR. There's no JS lint/test step; `ui.js`, `bangdeck.js`, `i18n.js`, and `debug-log.js` load as plain `<script>` tags with no build step, so a syntax slip only surfaces at runtime - `node --check src/whatever.js` is a fast sanity check before you push.

## Where things live

| Area | Path |
|---|---|
| App entrypoint, tray, global shortcut registration, window setup | `src-tauri/src/main.rs` |
| Window creation, sizing (compact/standard/roomy), spotlight positioning | `src-tauri/src/window.rs` |
| Tauri command handlers (the `invoke()` surface the frontend calls) | `src-tauri/src/commands.rs` |
| Config struct, defaults, load/save to `config.toml` | `src-tauri/src/config.rs` |
| First-run relocate-and-shortcut install step | `src-tauri/src/install.rs` |
| In-app updater (manifest fetch, download, checksum, swap-and-relaunch) | `src-tauri/src/updater.rs` |
| Theme marketplace client (fetch index, install/uninstall from a URL) | `src-tauri/src/marketplace.rs` |
| Built-in vs. on-disk theme resolution, `get_theme_css` | `src-tauri/src/themes.rs` |
| Plugin marketplace client (fetch index, install/uninstall from a URL) | `src-tauri/src/plugins.rs` |
| Locale loading, English-fallback merge | `src-tauri/src/locales.rs` |
| Advanced logging (ring buffer, log file, live process info) | `src-tauri/src/logging.rs` |
| Global shortcut (de)registration | `src-tauri/src/shortcuts.rs` |
| Tray icon and menu | `src-tauri/src/tray.rs` |
| Search UI / keyboard behavior | `src/vendor/engine/ui.js` |
| Bang parsing / URL building | `src/vendor/engine/bangdeck.js` |
| Engine list (compiled into the binary) | `src-tauri/resources/engines.json` |
| Default theme | `src-tauri/resources/themes/luma-default/` |
| Locale files (translation source) | `src-tauri/resources/locales/*.json` |
| Frontend locale loading and `data-i18n*` application | `src/i18n.js` |
| Main window + spotlight boot, config-changed handling | `src/main.js` |
| Settings window logic | `src/settings.js` |
| In-app debug console | `src/debug-log.js` |
| CI checks | `.github/workflows/ci.yml` |
| Release build + `manifest.json` generation | `.github/workflows/release.yml` |

`ui.js`, `bangdeck.js`, `i18n.js`, and `debug-log.js` load as plain `<script>` tags (no bundler), so keep them dependency-free and browser-compatible.

## How settings apply without a restart

This trips people up the first time they read the code, so it's worth spelling out: there's no file-watcher on `config.toml`. Instead, every settings change goes through a Tauri command that writes the file *and* emits a `luma://config-changed` event. Both the main window and the spotlight listen for that event in `src/main.js` and, on receiving it, re-fetch `get_config`, `get_theme_css`, and `get_engines`, then re-apply theme CSS, custom CSS, animations, spotlight branding, locale, and the engine list in place - no window reload, no restart. Settings' own window applies most fields locally as you type/toggle and lets the event handle propagating the change to any other open window.

This is also why editing `config.toml` by hand while Luma is running doesn't take effect until something re-reads it - there's no watcher on the file itself, only on the in-app write path.

## Adding a search engine

There are two very different things this can mean, and the wiki splits them for a reason:

- **A per-install custom engine** - what end users do from Settings' "Search engines" section, no rebuild needed. See [[Bangs and Search Engines]] for that flow.
- **Adding to the built-in catalog** - editing `src-tauri/resources/engines.json` and rebuilding, since that list is compiled straight into the binary via `include_str!`. This is the contributor path, covered below.

### Engine object shape

```json
{
  "name": "YouTube",
  "action": "https://www.youtube.com/results",
  "param": "search_query",
  "bang": "yt",
  "placeholder": "search videos"
}
```

| Field | Required | Meaning |
|---|---|---|
| `name` | yes | Display name, and the key used for `default_engine` and `enabled_builtin_engines`. |
| `action` | yes | Base URL. Empty for a local engine. |
| `param` | for normal engines | The query-string key the search term goes into, e.g. `?q=`. |
| `custom` | for URL-concatenation engines | `true` means the (URL-encoded) query is appended directly to `action` instead of a `key=value` pair - used for sites like Spotify/Perplexity/Giphy whose search URLs are just `https://example.com/search/<term>`. |
| `bang` | yes | The word after `!`, e.g. `yt` for `!yt`. Case-insensitive, no leading `!`. |
| `extra` | no | Extra fixed query params always sent, e.g. arXiv's `searchtype=all`. |
| `local` | no | `true` for an engine that hands off to the OS instead of resolving to a URL (`!local`, `!open`). |
| `placeholder` | no | Input placeholder shown while that engine is selected. |

### A third shape you won't find in `engines.json`: `template`

`bangdeck.js`'s `buildSearchUrl()` actually branches three ways, not two:

```js
buildSearchUrl(engineKey, query) {
  const cfg = this.engines[engineKey];
  if (!cfg || !query || cfg.local) return null;

  if (cfg.template) {
    return cfg.action.replace(/%s/g, encodeURIComponent(query));
  }
  if (cfg.custom) {
    return cfg.action + encodeURIComponent(query);
  }
  const url = new URL(cfg.action);
  // ...falls through to the plain `param` case
}
```

`template: true` is never written into `engines.json` by hand - `get_engines()` (`commands.rs`) tags it on automatically for every engine in `config.toml`'s `[search] custom_engines`, taking the literal `%s` the user typed in Settings and substituting it at search time. So the three engine "shapes" in practice are: built-in **plain `param`** engines (query string), built-in **`custom`** engines (URL concatenation, no query string), and **`template`** engines (always user-added, always `%s` substitution, always tagged `user_added: true` too). None of the 74 built-in catalog entries currently use `template` - it's exclusively how custom engines round-trip through the same search pipeline as built-in ones.

### Adding to the built-in catalog itself

Add an entry to `src-tauri/resources/engines.json` following the shape above, pick a bang that doesn't collide with an existing one (Settings' "Add engine" form checks collisions for custom engines, but the static catalog has no such check - only code review), rebuild, and open a PR. See [[Bangs and Search Engines]] for the full current table.

## Publishing a theme to the marketplace

See [[Theming]] for the folder layout (`theme.json` + `theme.css`) and the CSS variables Luma's markup relies on. To get a theme into the in-app marketplace so anyone can install it with one click:

1. Put the theme's folder under `marketplace/themes/<your-id>/` in this repo.
2. Add an entry to `marketplace/index.json` pointing at its raw `theme.css`/`theme.json` URLs on `raw.githubusercontent.com` - match the shape of the existing six entries.
3. Open a PR.

Prefer not to deal with git and a PR? Open a [theme submission issue](../../issues/new?template=theme_submission.yml) instead - fill in the form with a link to your `theme.css` (a Gist works fine) and it'll get added for you. Small palette-only themes don't need a PR at all for this reason.

Once merged, your theme shows up for everyone under Settings → Appearance → Theme marketplace - no update needed, since `fetch_marketplace_index()` (`marketplace.rs`) does a plain, uncached `GET` of `marketplace/index.json` from `raw.githubusercontent.com` every time Settings loads the Appearance tab, switches marketplace page, or you click Prev/Next.

## Publishing a plugin to the marketplace

See [[Plugins]] for the folder layout (`plugin.json` + `plugin.js`) and the `LumaPlugin.register({ handle })` contract every plugin implements. To get a plugin into the in-app marketplace:

1. Put the plugin's `plugin.js` (and, optionally, `plugin.json`) somewhere with a stable raw URL - either under `marketplace/plugins/<your-id>/` in this repo, or hosted elsewhere (a Gist works).
2. Add an entry to `marketplace/plugins/index.json` (`id`, `name`, `author`, `description`, `js_url`, and optionally `json_url` if you're not bundling the manifest into the JS itself) pointing at the raw URL(s).
3. Open a PR.

`marketplace/plugins/index.json` currently lists Luma's own Time & Date plugin only - no third-party plugin has been submitted yet. Plugin JS now runs isolated in a sandboxed iframe with no network access (see [[Plugins]]'s sandbox section), and `scripts/scan-marketplace.js` runs in CI against everything under `marketplace/`, but a submission still gets a manual read before merge. `fetch_plugin_marketplace_index()` (`plugins.rs`) fetches it fresh from `raw.githubusercontent.com` every time Settings loads the Plugin marketplace section, the same uncached-`GET`-per-load pattern the theme marketplace uses.

### A gotcha worth knowing before you edit `index.json`

The marketplace catalog (`marketplace/index.json`) and each theme's own `marketplace/themes/<id>/theme.json` are **two separate copies of the same metadata** (name, author, id) - nothing keeps them in sync automatically. If you rename a theme or change its author, you have to edit both files, in the same PR. The in-app marketplace grid renders from `index.json` alone; a mismatched `theme.json` only matters if someone installs the theme and later inspects the local copy. Editing only one of the two is exactly the kind of change that looks committed and correct in the file you touched, while the marketplace keeps showing the old value indefinitely - it isn't a caching bug, there's no cache in this path at all, just a second data source nobody updated.

## Contributing a translation back

See [[Community Translations]] for the end-user side of making a translation - it's a single JSON file, no code changes and no rebuild required to try it locally. To make your locale one of the built-in options everyone gets automatically:

1. Put your file at `src-tauri/resources/locales/<locale-id>.json`.
2. Add its `(id, display_name)` entry to `BUILTIN_LOCALES` in `src-tauri/src/locales.rs`.
3. Open a PR.

It'll need a rebuild to test that part, since built-in locales are compiled into the binary via `include_str!` - but the translation work itself is done entirely by editing a JSON file, same as testing it locally.

### How the English-fallback merge actually works

`locales::strings_for()` always starts from the full English map, then - unless the requested locale *is* English - overlays whatever keys the target locale's file defines on top of it, key by key, skipping `_display_name` (that's picker-display metadata, never a UI string). A locale file that's missing a key, or predates a string added in a later Luma version, silently falls through to the English value for just that key rather than breaking or showing blank. There's no pluralization support and no RTL handling anywhere in this pipeline or in `src/i18n.js` - both are outside Luma's current scope, so don't assume either exists when writing or reviewing a locale.

## Logging from code

Backend code logs through `crate::logging::{info, warn, error, debug}` (in `src-tauri/src/logging.rs`), which both prints to stderr unconditionally and, when `debug_logging` is on, pushes into the ring buffer, the live console (via a `luma://log` event), and the log file. Frontend code calls the `log_client_event` command, or the small wrapper `src/debug-log.js` exposes as `window.LumaDebugLog.record(level, message)` - that's what the `dlog()` helpers in `main.js`/`settings.js` call. See [[Logging and Diagnostics]] for the on-disk format and what a user-facing bug report looks like.

## How the first-run install step works

Covered from the user's side in [[Installation]] - here's the mechanism. On every launch, `install::maybe_relocate_and_relaunch()` (`src-tauri/src/install.rs`) checks whether the running executable's path already matches the platform's installed location (`%LOCALAPPDATA%\Luma\luma.exe` on Windows, `~/.local/share/Luma/luma` on Linux). If it already matches - which is true for every launch after the first, including from a shortcut - the function returns immediately and does nothing.

If it doesn't match (a fresh download run from `~/Downloads` or similar), it copies itself into the installed location (via a `.new` temp file, then an atomic rename), marks it executable on Unix, creates a Desktop/Start-Menu shortcut on Windows (via a tiny generated VBScript run through `cscript`) or a `.desktop` entry plus optional Desktop shortcut on Linux, then spawns the installed copy and exits the original process. macOS has no `install_dir()` implementation at all - the function is a no-op there, which is why macOS binaries just run from wherever they are with no relocate step; see [[Installation]]'s troubleshooting section for the Gatekeeper flow that's macOS's actual first-run friction instead.

## How releases and the in-app updater work

Two independent things happen when a `v*` tag is pushed (or `release.yml` is dispatched manually):

1. **`release.yml`** builds all four platform binaries in a matrix, then a second job downloads all of them, computes a SHA-256 for each, and writes a `manifest.json` containing the release's git commit (first 12 characters), a UTC build timestamp, and each asset's filename + checksum, keyed by platform (`linux-x64`, `macos-arm64`, `macos-x64`, `windows-x64`). That manifest and all four binaries are attached to the GitHub Release as a draft.
2. **`updater.rs`**'s `check_for_update` command fetches that same `manifest.json` from `.../releases/latest/download/manifest.json` and compares its `commit` field against the running build's own embedded commit SHA (`logging::BUILD_SHA`, with any `-dirty` suffix trimmed). If they differ, an update is available - there's no semantic version comparison anywhere in this path, it's purely "is the latest release a different commit than what I was built from."

Installing (`apply_update`) downloads the asset matching `platform_key()` for the current OS/arch, hashes it while streaming to a temp file next to the running executable, and only proceeds if that hash matches the manifest's `sha256` exactly - a mismatch aborts and deletes the temp file rather than installing anything unverified. On Unix it's a straight `rename` over the running binary followed by a relaunch; on Windows (which can't overwrite a running `.exe`) it renames the current binary aside to `<name>.old` first, retrying the rename up to 20 times at 250ms intervals to ride out AV/indexer file locks, moves the new binary into place, relaunches, then deletes the `.old` file.

The release workflow deliberately re-uses one rolling `Release` tag forever rather than cutting a new tag per version - that's *why* the updater compares commits instead of tags/versions. A `workflow_dispatch` run with a different `tag` input makes a one-off release the updater's `RELEASE_BASE_URL` (which always points at `releases/latest`) won't pick up at all - useful for a preview build you don't want auto-installed everywhere.

## Marketplace internals

Beyond the publishing steps above: `fetch_marketplace_index()` fetches `marketplace/index.json` fresh on every call (see the "gotcha" note under Publishing above), `install_theme_from_url` downloads the CSS, sanity-checks it contains at least one `{`/`}` pair, and writes it into the config themes directory; `uninstall_theme` and `is_builtin_theme` (`config.rs`) work together so a bundled theme can never be deleted, only a marketplace-installed or hand-added one. `get_theme_css` (`commands.rs`, backed by `themes.rs`) resolves whichever theme id is active - built-in (compiled in) or on-disk (in `<config dir>/themes/`) - to its actual CSS text; the frontend never reads theme files directly, everything goes through that one command.

## Reporting bugs and requesting features

Use the issue templates rather than a blank issue where possible - they ask for the details that usually get requested anyway (OS, version, `browser_mode`, repro steps):

- [Bug report](../../issues/new?template=bug_report.yml)
- [Feature request](../../issues/new?template=feature_request.yml)
- [Theme submission](../../issues/new?template=theme_submission.yml)

For anything that isn't a concrete bug or a specific feature ask - an open-ended idea, a question about how something works - [Discussions](../../discussions) is a better fit than an issue.
