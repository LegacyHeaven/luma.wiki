# Creating a Theme

This is the authoring guide: the manifest schema, the full CSS variable reference, and how to get a theme into the marketplace. If you just want to install or switch themes, see [[Theming]] instead - this page is for building one.

### Contents

- [The manifest](#the-manifest)
- [Starting point: default vs. blank](#starting-point-default-vs-blank)
- [CSS variable reference](#css-variable-reference)
- [Styling the spotlight specifically](#styling-the-spotlight-specifically)
- [The sanitizer](#the-sanitizer)
- [Testing locally](#testing-locally)
- [Publishing to the marketplace](#publishing-to-the-marketplace)
- [Next](#next)

## The manifest

A theme is a folder with two files:

```
my-theme/
├── theme.json     # manifest
└── theme.css      # the stylesheet
```

`theme.json`:

```json
{
  "id": "my-theme",
  "name": "My Theme",
  "author": "you",
  "version": "1.0.0",
  "description": "A short description.",
  "type": "dark",
  "css": "theme.css"
}
```

`id` is what you set `appearance.theme` to in `config.toml` (see [[Configuration]]) - make it a unique, filesystem-safe slug.

## Starting point: default vs. blank

Two themes ship built into the binary itself (compiled in via `include_str!`, seeded into `<config dir>/themes/` on every launch, and never deletable): `luma-default`, the full purple/glow look, and `blank`, a plain grayscale base with no glow, gradients, or animation. Copy whichever is closer to where you're headed:

- `src-tauri/resources/themes/luma-default/` - a full worked example with every variable set to a real color, plus the glow/gradient/animation rules.
- `src-tauri/resources/themes/blank/` - the same structure with the decoration stripped out, meant as a clean starting point instead of un-styling the default.

A palette swap is the fastest theme to make from either: copy the folder, edit the variables below, rename `id`/`name`/`author`, done. For a deeper reskin, the classes each stylesheet styles are commented in `theme.css` - `.brand`, `.motto`, `.searchbar-tag`, `.search-box`, `.engine-selector` / `.engine-list`, `.hint`, and the `body.spotlight-mode` rules covered below.

## CSS variable reference

```css
:root {
  --color-white: #fff;
  --color-dark-mode: #0a0510;
  --color-purple: #8000ff;
  --color-light-purple: #cf59e6;
  --color-light-blue: #f5f2ff;
  --color-gray: #c4c4c4;
  --box-first-color: #180d29;      /* dropdown item background */
  --box-border-color: #3a1f5c;     /* borders throughout */
  --font-family: 'Fira Code', 'JetBrains Mono', 'Cascadia Code', monospace;
}
```

| Variable | Used for |
|---|---|
| `--color-white` | Primary text - the brand wordmark, active/selected text, headings |
| `--color-dark-mode` | The app background |
| `--color-purple` | Accent - focus rings, hover borders, the brand dot, scrollbar thumb |
| `--color-light-purple` | Secondary accent - links, active engine name, hover text |
| `--color-light-blue` | Highlight glow (search box focus shadow) |
| `--color-gray` | Secondary/muted text - hints, placeholders, descriptions |
| `--box-first-color` | Background for dropdown items, log lines, and boxed panels |
| `--box-border-color` | Borders on inputs, dropdowns, and panels throughout |
| `--font-family` | Every piece of text in the app - it's a monospace UI end to end |

The six community themes in the marketplace (`marketplace/themes/`: Material Blue, Neon Pink, Emerald, Amber Sunset, Nord, Solarized Dark) are all palette-only swaps of this same variable set - a second set of worked examples alongside `luma-default` and `blank`.

## Styling the spotlight specifically

Luma adds a `spotlight-mode` class to `<body>` when the floating spotlight is showing - your theme's `theme.css` already applies there since both windows share it, but use the class to hide chrome that doesn't belong in a small floating window and to style the panel itself:

```css
body.spotlight-mode .hint,
body.spotlight-mode .particles,
body.spotlight-mode .motto {
  display: none;
}

body.spotlight-mode .search-shell {
  background: rgba(10, 5, 16, .92);
  border-radius: 12px;
  backdrop-filter: blur(18px);
}
```

`.search-shell` wraps the engine selector and search box - it's what should look like a floating panel.

## The sanitizer

Both a theme's `theme.css` and Settings' "Custom CSS" box run through the same sanitizer before Luma applies them: `@import`, `expression()`, `javascript:` URLs, and `-moz-binding` are stripped out. Write CSS as normal - the sanitizer only matters if you're deliberately trying something exotic, in which case expect it to get quietly removed rather than applied.

## Testing locally

Drop your folder into `<config dir>/themes/` and reopen Settings → Appearance - Luma re-scans that folder every time Settings loads, no restart needed. `<config dir>` is the same directory [[Writing a Plugin]] documents for plugins:

| OS | Path |
|---|---|
| Linux | `~/.config/luma/themes/` |
| macOS | `~/Library/Application Support/dev.luma.app/themes/` |
| Windows (installed build) | next to `luma.exe`, typically `%LOCALAPPDATA%\Luma\themes\` |
| Windows (`npm run dev` / a debug build you run yourself) | next to *that* binary instead, e.g. `src-tauri\target\debug\themes\` |

## Publishing to the marketplace

1. Put the theme's folder under `marketplace/themes/<your-id>/` in this repo.
2. Add an entry to `marketplace/index.json`: `id`, `name`, `author`, `description`, `css_url`, `colors` (a short array of hex swatches shown in the marketplace preview), and optionally `json_url` if `theme.json` isn't sitting right next to the CSS. Point `css_url`/`json_url` at `raw.githubusercontent.com` and match the shape of the existing six entries.
3. Open a PR.

Prefer not to deal with git and a PR? Open a [theme submission issue](../../issues/new?template=theme_submission.yml) instead - fill in the form with a link to your `theme.css` (a Gist works fine) and it'll get added for you. Small palette-only themes don't need a PR at all for this reason.

Once merged, your theme shows up for everyone under Settings → Appearance → Theme marketplace with no update needed - `fetch_marketplace_index()` does a plain, uncached fetch of `marketplace/index.json` every time Settings loads the Appearance tab or pages the marketplace list.

If someone installs by pasting a raw `theme.css` URL directly instead of going through the marketplace grid, `install_theme_from_url` (`marketplace.rs`) handles it: it fetches over HTTPS only (any other scheme is rejected outright), caps the download at 512KB, and requires the body isn't empty and contains at least one `{`/`}` pair before treating it as CSS. If no `json_url` is given it fabricates a minimal `theme.json` from whatever id/name/author hints it has, running the id through `slugify()` - lowercase, every run of non-alphanumeric characters collapsed to a single dash, trimmed, falling back to `"custom-theme"` if nothing usable is left - and that slug is also the folder name it writes into `<config dir>/themes/`.

### A gotcha worth knowing before you edit `index.json`

`marketplace/index.json` and each theme's own `marketplace/themes/<id>/theme.json` are **two separate copies of the same metadata** (name, author, id) - nothing keeps them in sync automatically. If you rename a theme or change its author, edit both files in the same PR. The in-app marketplace grid renders from `index.json` alone; a mismatched `theme.json` only matters once someone installs the theme and inspects the local copy. Editing only one of the two looks committed and correct in the file you touched, while the marketplace keeps showing the old value indefinitely - there's no cache in this path at all, just a second data source nobody updated.

## Next

- [[Theming]] for the end-user install/uninstall/custom-CSS flow
- [[Writing a Plugin]] for the plugin side of the same marketplace
- [[Developer Guide|Contributing]] for dev environment setup and where everything else lives in the codebase
