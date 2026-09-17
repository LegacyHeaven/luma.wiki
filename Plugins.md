# Plugins

Plugins add quick-answer bangs - type `@time`, get the time back, no page load. They sit next to search engines: a bang, but one that runs a small piece of JS instead of building a search URL.

### Contents

- [A plugin is a folder with two files](#a-plugin-is-a-folder-with-two-files)
- [The built-in example: Time & Date](#the-built-in-example-time--date)
- [How a plugin bang is triggered](#how-a-plugin-bang-is-triggered)
- [Installing a plugin](#installing-a-plugin)
- [Enabling, disabling, and uninstalling](#enabling-disabling-and-uninstalling)
- [A word on the sandbox - there isn't one](#a-word-on-the-sandbox---there-isnt-one)
- [Next](#next)

## A plugin is a folder with two files

```
my-plugin/
├── plugin.json    # manifest
└── plugin.js      # the handler
```

`plugin.json`:

```json
{
  "id": "my-plugin",
  "name": "My Plugin",
  "author": "you",
  "version": "1.0.0",
  "description": "A short description.",
  "entry": "plugin.js",
  "bangs": [
    { "word": "mybang", "name": "My Bang" }
  ]
}
```

`id` is the folder name Luma expects under `<config dir>/plugins/` - make it a unique, filesystem-safe slug. `entry` names the JS file to load (defaults to `plugin.js` if omitted). Each entry in `bangs` is one trigger word plus a display name shown in the engine list; a plugin can register more than one bang from the same `plugin.js`. `version` and `description` are for humans (shown in the marketplace) - Luma itself doesn't read them.

## The built-in example: Time & Date

Luma ships one plugin out of the box, `time-date`, answering `@time` and `@date`. Its `plugin.js` is the whole contract a plugin has to follow:

```js
LumaPlugin.register({
  handle: function (bangWord) {
    var now = new Date();
    if (bangWord === "time") {
      return { text: now.toLocaleTimeString() };
    }
    if (bangWord === "date") {
      return { text: now.toLocaleDateString() };
    }
    return null;
  },
});
```

Call `LumaPlugin.register()` once with a `handle(bangWord)` function. `bangWord` is whichever of your manifest's `bangs[].word` values the user typed (lowercased). Return `{ text: "..." }` to show that text in a popup, or `null`/nothing for "no answer" (Luma shows a generic "No answer for that" message instead). Time & Date is a good starting point to copy for a new plugin.

## How a plugin bang is triggered

Luma's bang parser accepts either `!` or `@` as the trigger character, so plugin bangs read as `@time` rather than `!time` - visually distinct from search-engine bangs, though `!time` works identically since both characters resolve through the same bang table. Unlike a search engine, a plugin bang works with **no query text at all** - `@time` alone is a complete, valid search; you don't need to type anything after it.

## Installing a plugin

Three ways, same as themes:

- **From the marketplace** - Settings → Search & apps → Plugin marketplace shows community plugins. Click one to install, no restart needed - it shows up in the Plugins list right above it, enabled by default.
- **By URL** - paste a raw `plugin.js` URL into the marketplace section's install box. If the plugin doesn't also publish a `plugin.json`, Luma writes a minimal one for you from the URL/name you give it.
- **By hand** - drop the folder into `<config dir>/plugins/` (Settings → "Open plugins folder" takes you straight there). Luma re-scans the plugins folder each time Settings loads.

## Enabling, disabling, and uninstalling

Every plugin in the Settings → Search & apps → Plugins list has a checkbox to enable or disable it without removing its files, and an X to uninstall it outright (deletes its folder from `<config dir>/plugins/`). The built-in Time & Date plugin can be disabled like any other, but its folder can't be deleted - `is_builtin_plugin()` keeps built-in plugins from being uninstalled the same way `is_builtin_theme()` protects built-in themes.

## A word on the sandbox - there isn't one

This is worth stating plainly rather than glossing over: plugin JS runs via `new Function("LumaPlugin", source)`, with only a `register()` capability handed to it - no `window`, no `document`, no `invoke` passed in directly. That stops a plugin from casually reaching Luma's own frontend state, but it does **not** stop a plugin's code from reaching the page's global scope by other means; this is not a real security boundary, just friction against accidental interference. Luma doesn't run any static or runtime scanning on plugin code today (tracked as a known gap, along with the same question for marketplace themes and locale files) - only install a plugin whose source you trust, the same way you'd think twice before running someone else's shell script. This is also why the marketplace index ships empty by default rather than pre-populated with third-party plugins.

## Next

- [Configuration](Configuration) for where `<config dir>` actually is on your platform
- [Bangs and Search Engines](Bangs-and-Search-Engines) for how the same `!`/`@` bang table resolves ordinary search engines
- [Contributing / Developer Guide](Contributing) if you're building a plugin for the marketplace, not just yourself
