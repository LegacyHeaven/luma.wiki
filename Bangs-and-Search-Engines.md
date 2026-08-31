# Bangs and Search Engines

Luma resolves search input two ways:

- **`!bang query`** - jumps straight to a specific engine, e.g. `!yt lofi beats` searches YouTube.
- **plain query** - uses whichever engine is currently selected (the dropdown, or your configured `default_engine` - see [[Configuration]]).

The parsing logic lives in one place, [`src/vendor/engine/bangdeck.js`](https://github.com/LegacyHeaven/luma/blob/main/src/vendor/engine/bangdeck.js), and the engine list is [`src-tauri/resources/engines.json`](https://github.com/LegacyHeaven/luma/blob/main/src-tauri/resources/engines.json).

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
| `name` | yes | Display name, and the key used for `default_engine`. |
| `action` | yes | Base URL. |
| `param` | for normal engines | The query-string key the search term goes into, e.g. `?q=`. |
| `custom` | for URL-concatenation engines | `true` means the (URL-encoded) query is appended directly to `action` instead of a `key=value` pair - used for sites like Spotify/Perplexity/Giphy whose search URLs are just `https://example.com/search/<term>`. |
| `bang` | yes | The word after `!`, e.g. `yt` for `!yt`. Case-insensitive, no leading `!`. |
| `extra` | no | Extra fixed query params always sent, e.g. arXiv's `searchtype=all`. |
| `placeholder` | no | Input placeholder shown while that engine is selected. |

Luma ships about 70 engines out of the box - see `engines.json` for the full current list.

## Adding a bang

Add an engine object to `src-tauri/resources/engines.json` and rebuild - the list is compiled straight into the binary, so there's no separate config file to edit at runtime yet. If you'd like a settings UI for custom bangs without rebuilding, that's an open contribution - see [[Contributing]].

## Bang collisions

If two engines claim the same `bang`, the one later in `engines.json` wins. Pick something that doesn't collide with a built-in bang unless you're intentionally overriding it.

## Next

- [[Contributing]] to open a PR adding an engine
- [[Configuration]] to set your `default_engine`
