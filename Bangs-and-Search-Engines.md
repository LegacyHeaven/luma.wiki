# Bangs and Search Engines

Luma resolves search input two ways:

- **`!bang query`** - jumps straight to a specific engine, e.g. `!yt lofi beats` searches YouTube.
- **plain query** - uses whichever engine is currently selected (the dropdown, or your configured `default_engine` - see [[Configuration]]).

The parsing logic lives in one place, [`src/vendor/engine/bangdeck.js`](https://github.com/LegacyHeaven/luma/blob/main/src/vendor/engine/bangdeck.js), and the built-in engine list is [`src-tauri/resources/engines.json`](https://github.com/LegacyHeaven/luma/blob/main/src-tauri/resources/engines.json).

## The default engine list is short on purpose

A fresh install only shows **Google**, **MyPC**, and **Open** in the picker - the rest of the ~70-engine catalog is there but dormant, so the picker isn't overwhelming out of the box. Turn any of them back on from Settings' "More search engines" list; once enabled, both the picker entry and its `!bang` work.

## `!mypc` and `!open`: local engines

Two entries in the catalog don't search the web - they hand off to your OS instead:

- **`!mypc <query>`** - your platform's own file search: Windows Search (`search-ms:`), Spotlight (`mdfind`) on macOS, or a filesystem search on Linux.
- **`!open <name>`** - launches an installed app by name (Windows Start Menu, macOS `open -a`, a Linux `.desktop` lookup). If it can't find a match, it opens a native file picker so you can point at the app yourself - that choice is saved under Settings' "Custom selected apps," so the same `!open <name>` launches it directly from then on.

These are marked `"local": true` in `engines.json` and never appear in the "pick your default engine" dropdown, since there's no URL for a plain-query fallback to use.

## Engine object shape

```json
{
  "name": "YouTube",
  "action": "https://www.youtube.com/results",
  "param": "search_query",
  "bang": "yt",
  "placeholder": "search videos"
}
```

| Field | Required | Meaning |
|---|---|---|
| `name` | yes | Display name, and the key used for `default_engine` and `enabled_builtin_engines`. |
| `action` | yes | Base URL. Empty for a `local` engine. |
| `param` | for normal engines | The query-string key the search term goes into, e.g. `?q=`. |
| `custom` | for URL-concatenation engines | `true` means the (URL-encoded) query is appended directly to `action` instead of a `key=value` pair - used for sites like Spotify/Perplexity/Giphy whose search URLs are just `https://example.com/search/<term>`. |
| `bang` | yes | The word after `!`, e.g. `yt` for `!yt`. Case-insensitive, no leading `!`. |
| `extra` | no | Extra fixed query params always sent, e.g. arXiv's `searchtype=all`. |
| `local` | no | `true` for an engine that hands off to the OS instead of resolving to a URL - see above. |
| `placeholder` | no | Input placeholder shown while that engine is selected. |

## Adding your own engine

Settings' "Search engines" section adds one at runtime - name, a search URL with `%s` where the query goes, and a bang - no rebuild needed. It's saved to `config.toml` under `[search] custom_engines` (see [[Configuration]]).

Adding to the built-in catalog itself instead means editing `src-tauri/resources/engines.json` and rebuilding, since that list is compiled straight into the binary. See [[Contributing]] to open a PR for that.

## Bang collisions

If two engines claim the same `bang`, the one registered later wins. Pick something that doesn't collide with a built-in bang unless you're intentionally overriding it - Settings' "Add engine" form checks for this and refuses a colliding bang.

## Next

- [[Configuration]] to set your `default_engine` and enabled engines
- [[Contributing]] to open a PR adding a built-in engine
