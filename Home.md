# LUMA

**One search. Every direction.** A fast, open-source spotlight-style search launcher for Linux, macOS and Windows, built with [Tauri](https://tauri.app).

New to LUMA? Start with [Installation](Installation), then [Configuration](Configuration) once it's running.

## Wiki contents

- **[Installation](Installation)** — prebuilt binaries, first-run behavior, uninstalling, and building from source
- **[Configuration](Configuration)** — every `config.toml` field, explained
- **[Theming](Theming)** — the CSS variable reference, installing themes, and publishing to the marketplace
- **[Bangs and Search Engines](Bangs-and-Search-Engines)** — the full built-in bang table and how to add your own
- **[Logging and Diagnostics](Logging-and-Diagnostics)** — the advanced logging system, log format, and debug console
- **[Community Translations](Community-Translations)** — add a new language in one file
- **[Contributing](Contributing)** — dev setup, pre-PR checks, and where things live in the codebase

## At a glance

- Plain queries search Google (the default engine) directly; a `!bang` and a query jumps straight to one of 70+ other engines
- `!mypc` searches files on your own machine, `!open` launches an installed app by name — both work offline, no network request involved
- Two windows: a normal resizable **main window**, and a frameless **spotlight** bar summoned anywhere with a keyboard shortcut (`Alt+Space` by default)
- Themes switch instantly from Settings — pick one from the built-in marketplace with one click, or drop in your own `theme.css`
- A built-in updater checks GitHub on launch and can install a new version itself
- Advanced logging is off by default; turn it on for a live debug console plus a rotating log file
- The interface is available in English and Dutch, with more languages just a locale file away
- Every window shares one custom titlebar, so LUMA looks and installs the same way on every platform

## Quick links

- [Download the latest release](../../releases)
- [Browse the source](../../)
- [Report a bug](../../issues/new?template=bug_report.yml) or [request a feature](../../issues/new?template=feature_request.yml)
- [Ask a question in Discussions](../../discussions)
- [Submit a theme](../../issues/new?template=theme_submission.yml) to the marketplace

---

LUMA is [MIT licensed](../../blob/main/LICENSE) — do whatever you like with it, forks included.