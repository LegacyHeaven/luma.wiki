# Plugins

Plugins add quick-answer bangs - type `@time`, get the time back, no page load. They sit next to search engines: a bang, but one that runs a small piece of JS instead of building a search URL. Luma doesn't ship any plugin pre-installed - even its own example, Time & Date (answering `@time` and `@date`), is a one-click marketplace install like any other.

### Contents

- [How a plugin bang is triggered](#how-a-plugin-bang-is-triggered)
- [Installing a plugin](#installing-a-plugin)
- [Enabling, disabling, and uninstalling](#enabling-disabling-and-uninstalling)
- [Next](#next)

## How a plugin bang is triggered

Plugin bangs use `@` instead of `!` - `@time`, not `!time` - so they're visually distinct from search-engine bangs, which stay on `!`. Unlike a search engine, a plugin bang works with **no query text at all** - `@time` alone is a complete, valid search; you don't need to type anything after it.

## Installing a plugin

Three ways, same as themes:

- **From the marketplace** - Settings → Customize → Plugins shows community plugins under "Plugin marketplace". Click one to install, no restart needed - it shows up in the Plugins list right above it, enabled by default.
- **By URL** - paste a raw `plugin.js` URL into the marketplace section's install box. If the plugin doesn't also publish a `plugin.json`, Luma writes a minimal one for you from the URL/name you give it.
- **By hand** - drop the folder into `<config dir>/plugins/` (Settings → Customize → Plugins → "Open plugins folder" takes you straight there). Luma re-scans the plugins folder each time Settings loads.

## Enabling, disabling, and uninstalling

Every plugin in the Settings → Customize → Plugins list has a checkbox to enable or disable it without removing its files, and an X to uninstall it outright (deletes its folder from `<config dir>/plugins/`). Nothing is protected from uninstalling the way `luma-default` is for themes - every plugin, including Time & Date, can be removed the same way.

Plugin JS runs isolated in a sandboxed iframe with no network access, so an installed plugin can't reach Luma's own state or phone home - see [[Writing a Plugin]] if you're curious how, or want to build one yourself.

## Next

- **[[Writing a Plugin]]** - the manifest schema, the handler contract, and publishing to the marketplace, if you want to build your own
- [Configuration](Configuration) for where `<config dir>` actually is on your platform
- [Bangs and Search Engines](Bangs-and-Search-Engines) for how the same `!`/`@` bang table resolves ordinary search engines
