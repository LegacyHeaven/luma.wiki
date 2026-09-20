# Writing a Plugin

This is the authoring guide: the manifest schema, the sandbox contract, and how to get a plugin into the marketplace. If you just want to install or manage a plugin, see [[Plugins]] instead - this page is for building one.

### Contents

- [The manifest](#the-manifest)
- [The handler contract](#the-handler-contract)
- [How the sandbox talks to the handler](#how-the-sandbox-talks-to-the-handler)
- [Security model](#security-model)
- [Testing locally](#testing-locally)
- [Publishing to the marketplace](#publishing-to-the-marketplace)
- [Next](#next)

## The manifest

A plugin is a folder with two files:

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

## The handler contract

`plugin.js` calls `LumaPlugin.register()` once with a `handle(bangWord, query)` function. Luma's own example, Time & Date, is the whole contract in a dozen lines:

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

`bangWord` is whichever of your manifest's `bangs[].word` values the user typed (lowercased). `query` is any text typed after the bang - plugin bangs use `@` (`@time`, not `!time`), and unlike a search engine a plugin bang is a complete, valid search with no query text at all. Return `{ text: "..." }` to show that text in a popup, or `null`/nothing for "no answer" (Luma shows a generic "No answer for that" message instead). Copy Time & Date's `plugin.js` as a starting point for a new plugin.

## How the sandbox talks to the handler

Your `plugin.js` never runs directly against the page - it's loaded into a hidden sandbox iframe (`src/plugin-sandbox.html`) and driven entirely by `postMessage`. Two message types matter:

- `{ type: "register", id, source }` - the sandbox runs `new Function("LumaPlugin", source)` against your file's text and expects it to call `register()` synchronously. It replies `{ type: "registered", id, ok, error }`; `ok` is `false` and `error` holds the caught exception's string if your file throws or never calls `register()`, or if `handle` isn't a function.
- `{ type: "handle", pluginId, bang, query, reqId }` - dispatched every time the matching bang is searched. The sandbox calls your `handle(bang, query)`, catches any exception, and replies `{ type: "handled", reqId, answer, error }`.

A thrown error inside `handle()` is caught and reported back rather than crashing anything, but it still means the user sees "No answer for that" - there's no separate error UI, so treat exceptions in your handler as equivalent to returning `null`.

## Security model

The sandbox iframe is `<iframe sandbox="allow-scripts">` with no `allow-same-origin`, which gives it an opaque, unique origin - it cannot read or touch the main window's `window`/`document` even by accident, and `window.__TAURI__`/`__TAURI_INTERNALS__` are deleted from it explicitly before your code ever runs. Its own CSP (`default-src 'none'; script-src 'unsafe-inline' 'unsafe-eval'`) blocks every network request a plugin might attempt - `fetch`, `XMLHttpRequest`, WebSocket, dynamic `import` - while still allowing the `new Function(...)` call the loader needs. `scripts/scan-marketplace.js` also runs in CI against everything under `marketplace/`, flagging plugin code that references `eval`, `fetch`, storage APIs, or Tauri globals before it can be merged.

None of this makes a plugin's *answers* trustworthy - only ship or install one whose source you'd be fine reading in full - but a plugin can no longer reach Luma's own state or the network regardless of what its code tries to do.

## Testing locally

Drop your folder straight into `<config dir>/plugins/` and reopen Settings → Customize → Plugins - Luma re-scans that folder every time the panel loads, no restart needed. Where `<config dir>` actually is depends on platform and, on Windows, on how you're running Luma:

| OS | Path |
|---|---|
| Linux | `~/.config/luma/plugins/` |
| macOS | `~/Library/Application Support/dev.luma.app/plugins/` |
| Windows (installed build) | next to `luma.exe`, typically `%LOCALAPPDATA%\Luma\plugins\` |
| Windows (`npm run dev` / a debug build you run yourself) | next to *that* binary instead, e.g. `src-tauri\target\debug\plugins\` |

Windows is portable rather than fixed: `config_dir()` resolves to the directory containing whatever executable is currently running (`config.rs`), which is what makes multiple side-by-side dev builds keep separate configs and plugin folders without extra setup. A one-time migration copies `config.toml` and any themes over from the old fixed `app_config_dir()` location the first time a build launches from a new location, but plugin folders aren't migrated by that step - if you're moving an existing dev install, copy `plugins/` over by hand.

## Publishing to the marketplace

1. Put `plugin.js` (and, optionally, `plugin.json`) somewhere with a stable raw URL - either under `marketplace/plugins/<your-id>/` in this repo, or hosted elsewhere (a Gist works).
2. Add an entry to `marketplace/plugins/index.json`: `id`, `name`, `author`, `description`, `js_url`, and optionally `json_url` if you're not bundling the manifest into the same folder.
3. Open a PR.

If you skip `json_url`, `install_plugin_from_url` (`plugins.rs`) generates a minimal manifest for you from whatever id/name/author hints it has, slugifying the id the same way theme installs do (see [[Creating a Theme]]'s note on `slugify()` - lowercase, non-alphanumerics collapsed to a single dash, falling back to `"custom-plugin"` if nothing usable is left) - and writes it into `<config dir>/plugins/<slugified-id>/` alongside the fetched `plugin.js`.

`marketplace/plugins/index.json` currently lists Luma's own Time & Date plugin only - no third-party plugin has been submitted yet. CI's `scan-marketplace.js` check and the sandbox above cover a submission's *behavior*, but every PR still gets a manual read before merge. `fetch_plugin_marketplace_index()` fetches the index fresh from `raw.githubusercontent.com` every time Settings loads the Plugin marketplace section - there's no caching, so a merged PR shows up for everyone immediately, and (as with themes, see [[Creating a Theme]]) `index.json` and a plugin's own `plugin.json` are two separate copies of the same metadata that nothing keeps in sync automatically.

## Next

- [[Plugins]] for the end-user install/enable/disable/uninstall flow
- [[Creating a Theme]] for the theme side of the same marketplace
- [[Developer Guide|Contributing]] for dev environment setup and where everything else lives in the codebase
