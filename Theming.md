# Theming

Luma's look is entirely CSS-variable driven.

### Contents

- [A theme is a folder with two files](#a-theme-is-a-folder-with-two-files)
- [Starting from the default theme](#starting-from-the-default-theme)
- [Built-in marketplace themes](#built-in-marketplace-themes)
- [Installing a theme](#installing-a-theme)
- [Uninstalling a theme](#uninstalling-a-theme)
- [Custom CSS without a whole new theme](#custom-css-without-a-whole-new-theme)
- [Spotlight mode](#spotlight-mode)
- [Next](#next)

## A theme is a folder with two files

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

`id` is what you set `appearance.theme` to in `config.toml` (see [Configuration](Configuration)) - make it a unique, filesystem-safe slug.

## Starting from the default theme

Copy `src-tauri/resources/themes/luma-default/` as a starting point. Its `theme.css` defines every custom property Luma's markup relies on:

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

A palette swap is the fastest theme to make: copy the folder, edit these nine variables, rename `id`/`name`/`author`, done. For a deeper reskin, the classes it styles are commented in `theme.css` - `.brand`, `.motto`, `.searchbar-tag`, `.search-box`, `.engine-selector` / `.engine-list`, `.hint`, and the `body.spotlight-mode` rules for the floating spotlight panel specifically (see below).

### What each variable actually touches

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

## Built-in marketplace themes

Six themes ship in the marketplace out of the box - a quick reference if you'd rather start from one of these than the default:

| Theme | Feel |
|---|---|
| Material Blue | Cool, Material-Design-inspired blue - calmer and more corporate |
| Neon Pink | Vibrant hot-pink/magenta with a synthwave edge |
| Emerald | Calm, nature-inspired green |
| Amber Sunset | Warm amber/orange |
| Nord | Cool arctic blues and grays, the classic Nord palette |
| Solarized Dark | The low-contrast editor classic, easy on the eyes |

Install any of these from Settings → Appearance → Theme marketplace, or use one's `theme.css` in `marketplace/themes/<id>/` in the repo as a second worked example alongside the default theme.

## Installing a theme

Two ways:

- **From the marketplace** - Settings → Appearance → Theme marketplace shows community themes with live color previews. Click one to install, no restart needed - it shows up in the theme picker right above it like any other theme. Past the first few, the list pages (Prev/Next) rather than scrolling forever.
- **By hand** - drop the folder into `<config dir>/themes/` (Settings → "Open themes folder" takes you straight there), or paste a `theme.css` URL into the marketplace section's "Add theme by URL" box. Luma re-scans the themes folder each time Settings loads.

## Uninstalling a theme

Every non-built-in theme in the picker has a small remove button next to it, and marketplace themes you've already installed show an "Uninstall" button in the marketplace list itself - either one deletes that theme's folder from `<config dir>/themes/`. If the theme you're removing is the active one, Luma falls back to the default theme automatically. This only removes theme folders Luma manages; a theme you're actively editing by hand can still just be deleted directly from the themes folder.

## Custom CSS without a whole new theme

Settings has a "Custom CSS" box for small tweaks that load after the active theme. It's saved to `config.toml` as `appearance.custom_css`. This is the fastest way to try a variable override without making a whole theme folder. Both this and any theme's `theme.css` are run through a sanitizer before being applied - `@import`, `expression()`, `javascript:` URLs, and `-moz-binding` are stripped, so pasted CSS from an untrusted source can't reach outside the stylesheet itself:

```css
:root {
  --color-purple: #00e0a8;
  --color-light-purple: #5be8c9;
}
```

## Spotlight mode

The floating spotlight reuses the same `theme.css`, so your theme works there automatically. Luma adds a `spotlight-mode` class to `<body>` when running in that mode - use it to hide chrome that doesn't belong in a small floating window, and style the panel itself:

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

Want your theme in the in-app marketplace instead of just a URL people paste in? See the [Developer Guide's publishing section](Contributing#publishing-a-theme-to-the-marketplace).

You can also just share the folder as a GitHub Gist, or point people at the "Add theme by URL" box if you'd rather not go through the marketplace at all.

## Next

- [Configuration](Configuration) to set `appearance.theme` to your new theme's id
- [Contributing / Developer Guide](Contributing) if you're building a theme for the marketplace, not just yourself
