# Luma

One search. Every direction.

Luma is a fast, open-source spotlight-style search launcher for Linux, macOS, and Windows, built with [Tauri](https://tauri.app). Type a plain query, or a `!bang` and a query to jump straight to one of 70+ search engines - Google, YouTube, GitHub, Wikipedia, Amazon, and plenty more - or to a file or app on your own machine with `!mypc` and `!open`.

## Wiki contents

- [Installation](Installation) - grab a prebuilt binary or build from source
- [Configuration](Configuration) - every `config.toml` field, explained
- [Theming](Theming) - build and install your own CSS theme, or publish one to the marketplace
- [Bangs and Search Engines](Bangs-and-Search-Engines) - the `!bang` system and how to add engines
- [Logging and Diagnostics](Logging-and-Diagnostics) - the advanced logging system, log format, and debug console
- [Community Translations](Community-Translations) - add a new language in one file
- [Contributing](Contributing) - dev setup, pre-PR checks, and where things live

## At a glance

- **Two ways to search** - a normal resizable window, or a floating spotlight opened with a global shortcut (`Alt+Space` by default, changeable in Settings)
- **70+ built-in search engines**, each reachable by its own `!bang` (`!yt`, `!gh`, `!wiki`, ...) - only Google, MyPC, and Open show by default; the rest are one toggle away in Settings
- **Results open however you like** - your default browser, or Luma's own built-in browser window
- **Fully themeable** - CSS-variable themes, a one-click community marketplace, or drop in your own `theme.css`
- **A real auto-updater** - Luma checks GitHub for a newer build and installs it itself, no separate download or installer to re-run
- **Advanced logging and a live debug console** - off and fully inert by default; turn it on for a timestamped log of everything Luma does, both live in-app and in a rotating file on disk
- **Localization** - the interface is available in English and Dutch, with live language switching and a community-editable locale file
- **One binary, no installer** - every release is a single runnable executable per platform, nothing to install or uninstall

## Quick links

- [Download the latest release](../../releases)
- [Browse the source](../..)
- [Report a bug or request a feature](../../issues)

---

Luma is MIT licensed. Found a mistake in these docs? Edit this page or [open an issue](../../issues).