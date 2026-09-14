# Contributing

Thanks for considering it. This page is the dev-facing counterpart to the rest of the wiki - if you just want to use Luma, the other pages (starting with [Home](Home)) are what you want instead.

## Setup

```bash
git clone https://github.com/LegacyHeaven/luma.git
cd luma
npm install
npm run dev
```

## Before opening a PR

```bash
cd src-tauri
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo build --release
```

CI (`.github/workflows/ci.yml`) runs the same checks on every push and PR to `main`, plus a smoke test on the bang-parsing engine - so a passing local run is a good predictor of a green PR.

## Where things live

| Area | Path |
|---|---|
| Search UI / keyboard behavior | `src/vendor/engine/ui.js` |
| Bang parsing / URL building | `src/vendor/engine/bangdeck.js` |
| Engine list | `src-tauri/resources/engines.json` |
| Default theme | `src-tauri/resources/themes/luma-default/` |
| Theme marketplace client (install/uninstall) | `src-tauri/src/marketplace.rs` |
| Locale loading, English-fallback merge | `src-tauri/src/locales.rs` |
| Locale files (translation source) | `src-tauri/resources/locales/*.json` |
| Frontend locale loading and `data-i18n*` application | `src/i18n.js` |
| Advanced logging (ring buffer, log file, live process info) | `src-tauri/src/logging.rs` |
| In-app debug console | `src/debug-log.js` |
| Spotlight window, tray, shortcuts, config | `src-tauri/src/` |

`ui.js`, `bangdeck.js`, `i18n.js`, and `debug-log.js` load as plain `<script>` tags (no bundler), so keep them dependency-free and browser-compatible.

## Adding a search engine

Add an entry to `src-tauri/resources/engines.json` (see [Bangs and Search Engines](Bangs-and-Search-Engines) for the shape), rebuild, and check your bang doesn't collide with an existing one.

## Adding or changing a theme

See [Theming](Theming) for the folder layout and the CSS variables Luma's markup relies on. Small palette-only themes don't need a PR at all - the [theme submission issue form](../../issues/new?template=theme_submission.yml) is enough if you'd rather not touch git.

## Adding a translation

See [Community Translations](Community-Translations) - it's a single JSON file, no code changes and no rebuild required to try it locally.

## Reporting bugs and requesting features

Use the issue templates rather than a blank issue where possible - they ask for the details that usually get requested anyway (OS, version, `browser_mode`, repro steps):

- [Bug report](../../issues/new?template=bug_report.yml)
- [Feature request](../../issues/new?template=feature_request.yml)
- [Theme submission](../../issues/new?template=theme_submission.yml)

For anything that isn't a concrete bug or a specific feature ask - an open-ended idea, a question about how something works - [Discussions](../../discussions) is a better fit than an issue.