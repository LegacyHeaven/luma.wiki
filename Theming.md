# Theming

Luma's look is entirely CSS-variable driven.

### Contents

- [Built-in themes](#built-in-themes)
- [Installing a theme](#installing-a-theme)
- [Uninstalling a theme](#uninstalling-a-theme)
- [Custom CSS without a whole new theme](#custom-css-without-a-whole-new-theme)
- [Next](#next)

## Built-in themes

Two themes are built into Luma itself and always available in the theme picker, no install needed: `luma-default`, the full purple/glow look Luma ships with, and `blank`, a plain grayscale base with no glow, gradients, or animation - a clean canvas if you'd rather not start from the default palette.

Beyond those two, six more ship in the marketplace - a quick reference if you'd rather start from one of these:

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

Settings has a "Custom CSS" box for small tweaks that load after the active theme, saved to `config.toml` as `appearance.custom_css`. This is the fastest way to try a variable override without making a whole theme folder - both this and any theme's `theme.css` are run through a sanitizer before being applied, so pasted CSS from an untrusted source can't reach outside the stylesheet itself:

```css
:root {
  --color-purple: #00e0a8;
  --color-light-purple: #5be8c9;
}
```

The full list of variables you can override this way, plus everything else about building a theme from scratch, is in [[Creating a Theme]].

## Next

- **[[Creating a Theme]]** - the manifest schema, the full CSS variable reference, and publishing to the marketplace, if you want to build your own
- [Configuration](Configuration) to set `appearance.theme` to your new theme's id
