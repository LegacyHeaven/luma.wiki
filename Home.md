# LUMA

**One search. Every direction.** A fast, open-source spotlight-style search launcher for Linux, macOS and Windows, built with [Tauri](https://tauri.app).

New to LUMA? Start with [Installation](Installation), then [Configuration](Configuration) once it's running.

### Contents

- [Using LUMA](#using-luma)
- [Building or extending LUMA](#building-or-extending-luma)
- [At a glance](#at-a-glance)
- [Quick links](#quick-links)

## Using LUMA

- **[Installation](Installation)** — prebuilt binaries, first-run behavior, uninstalling, and troubleshooting
- **[Configuration](Configuration)** — every `config.toml` field, explained, plus ready-made recipes
- **[Theming](Theming)** — the CSS variable reference, installing themes, and the marketplace
- **[Plugins](Plugins)** — quick-answer bangs like `@time`, installing them, and writing your own
- **[Bangs and Search Engines](Bangs-and-Search-Engines)** — the full built-in bang table and how to add your own
- **[Logging and Diagnostics](Logging-and-Diagnostics)** — the advanced logging system, log format, and debug console
- **[Community Translations](Community-Translations)** — add a new language in one file

## Building or extending LUMA

- **[Contributing / Developer Guide](Contributing)** — dev environment setup, pre-PR checks, where everything lives in the codebase, and a deep-dive into every internal system (the engine catalog's `template`/`custom`/`param` shapes, the marketplace, the updater, the first-run installer, and more)

## At a glance

- Plain queries search Google (the default engine) directly; a `!bang` and a query jumps straight to one of 74 built-in entries (72 web engines plus `!local` and `!open`)
- `!local` searches files on your own machine, `!open` launches an installed app by name — both work offline, no network request involved
- Two windows sharing the same frontend code: a normal resizable **main window** (Compact/Standard/Roomy, Roomy by default), and a frameless **spotlight** bar summoned anywhere with a keyboard shortcut (`Alt+Space` by default)
- Themes switch instantly from Settings, no restart — pick one from the built-in marketplace with one click, or drop in your own `theme.css`
- Plugins add quick-answer bangs like `@time` and `@date` — install from a marketplace, a URL, or by hand, same as themes
- LUMA notices when you go offline and quietly disables marketplace/update UI that needs a network, rather than showing confusing errors
- A built-in updater compares your build's commit against the latest release and can download, checksum-verify, and install a new one itself
- Advanced logging is off by default and fully inert while off; turn it on for a live debug console plus a rotating log file
- The interface is available in English and Dutch, with more languages just a locale file away — untranslated keys fall back to English automatically
- Every window shares one custom titlebar, so LUMA looks and installs the same way on every platform

## Quick links

- [Download the latest release](../../releases)
- [Browse the source](../../)
- [Report a bug](../../issues/new?template=bug_report.yml) or [request a feature](../../issues/new?template=feature_request.yml)
- [Ask a question in Discussions](../../discussions)
- [Submit a theme](../../issues/new?template=theme_submission.yml) to the marketplace

---

LUMA is [MIT licensed](../../blob/main/LICENSE) — do whatever you like with it, forks included.
