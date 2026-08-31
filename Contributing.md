# Contributing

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

CI runs the same three checks on every PR, plus a smoke test on the bang-parsing engine.

## Where things live

| Area | Path |
|---|---|
| Search UI / keyboard behavior | `src/vendor/engine/ui.js` |
| Bang parsing / URL building | `src/vendor/engine/bangdeck.js` |
| Engine list | `src-tauri/resources/engines.json` |
| Default theme | `src-tauri/resources/themes/luma-default/` |
| Spotlight window, tray, shortcuts, config | `src-tauri/src/` |

`ui.js` and `bangdeck.js` load as plain `<script>` tags (no bundler), so keep them dependency-free and browser-compatible.

## Adding a search engine

Add an entry to `src-tauri/resources/engines.json` (see [[Bangs and Search Engines]] for the shape), rebuild, and check your bang doesn't collide with an existing one.

## Adding or changing a theme

See [[Theming]] for the folder layout and the CSS variables Luma's markup relies on.

## Reporting bugs

[Open an issue](https://github.com/LegacyHeaven/luma/issues). For anything platform-specific, mention your OS and whether you're on `system` or `builtin` browser mode.
