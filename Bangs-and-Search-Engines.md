# Bangs and Search Engines

Luma resolves search input two ways:

- `!bang query` - jumps straight to a specific engine, e.g. `!yt lofi beats` searches YouTube.
- plain query - uses whichever engine is currently selected (the dropdown, or your configured `default_engine` - see [Configuration](Configuration)).

The parsing logic lives in one place, `src/vendor/engine/bangdeck.js`, and the built-in engine list is `src-tauri/resources/engines.json`.

## The default engine list is short on purpose

A fresh install only shows Google, MyPC, and Open in the picker - the rest of the catalog is there but dormant, so the picker isn't overwhelming out of the box. Turn any of them back on from Settings' "More search engines" list; once enabled, both the picker entry and its `!bang` work.

## `!mypc` and `!open`: local engines

Two entries in the catalog don't search the web - they hand off to your OS instead:

- `!mypc <query>` - your platform's own file search: Windows Search (`search-ms:`), Spotlight (`mdfind`) on macOS, or a filesystem search on Linux.
- `!open <name>` - launches an installed app by name (Windows Start Menu, macOS `open -a`, a Linux `.desktop` lookup). If it can't find a match, it opens a native file picker so you can point at the app yourself - that choice is saved under Settings' "Custom selected apps," so the same `!open <name>` launches it directly from then on.

These are marked `"local": true` in `engines.json` and never appear in the "pick your default engine" dropdown, since there's no URL for a plain-query fallback to use.

## The full built-in catalog

74 entries total - the 72 web engines below, plus `!mypc` and `!open` above. All of them are togglable individually from Settings' "More search engines" list.

### Search

| Bang | Engine |
|---|---|
| `!g` | Google |
| `!ddg` | DuckDuckGo |
| `!bing` | Bing |
| `!brave` | Brave |
| `!y` | Yahoo |
| `!ya` | Yandex |
| `!eco` | Ecosia |
| `!start` | Startpage |
| `!qw` | Qwant |

### Reference & knowledge

| Bang | Engine |
|---|---|
| `!wiki` | Wikipedia |
| `!word` | Wiktionary |
| `!px` | Perplexity |
| `!wa` | WolframAlpha |
| `!arxiv` | ArXiv |
| `!scholar` | GoogleScholar |
| `!ss` | SemanticScholar |
| `!pubmed` | PubMed |
| `!inv` | Investopedia |
| `!ud` | UrbanDictionary |

### Dev & code

| Bang | Engine |
|---|---|
| `!gh` | GitHub |
| `!gl` | GitLab |
| `!so` | StackOverflow |
| `!mdn` | MDN |
| `!npm` | npm |
| `!pypi` | PyPI |
| `!docker` | DockerHub |
| `!crates` | CratesIO |
| `!rtd` | ReadTheDocs |
| `!dev` | DevTo |
| `!hn` | HackerNews |
| `!kaggle` | Kaggle |

### Video & audio

| Bang | Engine |
|---|---|
| `!yt` | YouTube |
| `!sp` | Spotify |
| `!sc` | SoundCloud |
| `!vimeo` | Vimeo |
| `!bc` | Bandcamp |
| `!lastfm` | LastFM |
| `!tw` | Twitch |
| `!tt` | TikTok |
| `!gif` | Giphy |

### Social

| Bang | Engine |
|---|---|
| `!reddit` | Reddit |
| `!x` | X |
| `!fb` | Facebook |
| `!li` | LinkedIn |
| `!pin` | Pinterest |

### Shopping

| Bang | Engine |
|---|---|
| `!amazon` | Amazon |
| `!ebay` | eBay |
| `!etsy` | Etsy |

### Entertainment & media

| Bang | Engine |
|---|---|
| `!imdb` | IMDb |
| `!steam` | Steam |
| `!rt` | RottenTomatoes |
| `!lb` | Letterboxd |
| `!gr` | Goodreads |
| `!mal` | MyAnimeList |

### Images & design

| Bang | Engine |
|---|---|
| `!da` | DeviantArt |
| `!flickr` | Flickr |
| `!be` | Behance |
| `!dribbble` | Dribbble |
| `!unsplash` | Unsplash |

### News & maps

| Bang | Engine |
|---|---|
| `!news` | GoogleNews |
| `!map` | GoogleMaps |
| `!osm` | OpenStreetMap |
| `!arc` | ArchiveOrg |

### Work, learning & travel

| Bang | Engine |
|---|---|
| `!ph` | ProductHunt |
| `!cb` | Crunchbase |
| `!indeed` | Indeed |
| `!booking` | Booking |
| `!ta` | TripAdvisor |
| `!yelp` | Yelp |
| `!play` | GooglePlay |
| `!coursera` | Coursera |
| `!lyrics` | Genius |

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
| `action` | yes | Base URL. Empty for a local engine. |
| `param` | for normal engines | The query-string key the search term goes into, e.g. `?q=`. |
| `custom` | for URL-concatenation engines | `true` means the (URL-encoded) query is appended directly to `action` instead of a `key=value` pair - used for sites like Spotify/Perplexity/Giphy whose search URLs are just `https://example.com/search/<term>`. |
| `bang` | yes | The word after `!`, e.g. `yt` for `!yt`. Case-insensitive, no leading `!`. |
| `extra` | no | Extra fixed query params always sent, e.g. arXiv's `searchtype=all`. |
| `local` | no | `true` for an engine that hands off to the OS instead of resolving to a URL - see above. |
| `placeholder` | no | Input placeholder shown while that engine is selected. |

## Adding your own engine

Settings' "Search engines" section adds one at runtime - name, a search URL with `%s` where the query goes, and a bang - no rebuild needed. It's saved to `config.toml` under `[search] custom_engines` (see [Configuration](Configuration)).

## Bang collisions

If two engines claim the same bang, the one registered later wins. Pick something that doesn't collide with a built-in bang unless you're intentionally overriding it - Settings' "Add engine" form checks for this and refuses a colliding bang.

<details>
<summary><b>Adding to the built-in catalog</b> (click to expand) - for contributors; end users should use Settings' "Search engines" section above instead.</summary>

Adding to the built-in catalog itself instead of a per-install custom engine means editing `src-tauri/resources/engines.json` and rebuilding, since that list is compiled straight into the binary. Follow the same object shape documented above, pick a bang that doesn't collide with an existing one, and open a PR - see [Contributing](Contributing).

</details>

## Next

- [Configuration](Configuration) to set your `default_engine` and enabled engines
- [Contributing](Contributing) to open a PR adding a built-in engine