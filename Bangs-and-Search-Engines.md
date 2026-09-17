# Bangs and Search Engines

Luma resolves search input two ways:

- `!bang query` - jumps straight to a specific engine, e.g. `!yt lofi beats` searches YouTube.
- plain query - uses whichever engine is currently selected (the dropdown, or your configured `default_engine` - see [Configuration](Configuration)).

The parsing logic lives in one place, `src/vendor/engine/bangdeck.js`, and the built-in engine list is `src-tauri/resources/engines.json`.

### Contents

- [The default engine list is short on purpose](#the-default-engine-list-is-short-on-purpose)
- [`!mypc` and `!open`: local engines](#mypc-and-open-local-engines)
- [The full built-in catalog](#the-full-built-in-catalog)
- [Adding your own engine](#adding-your-own-engine)
- [Bang collisions](#bang-collisions)
- [Next](#next)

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

## Adding your own engine

Settings' "Search engines" section adds one at runtime - name, a search URL with `%s` where the query goes, and a bang - no rebuild needed. It's saved to `config.toml` under `[search] custom_engines` (see [Configuration](Configuration)).

## Bang collisions

If two engines claim the same bang, the one registered later wins. Pick something that doesn't collide with a built-in bang unless you're intentionally overriding it - Settings' "Add engine" form checks for this and refuses a colliding bang.

Want to add one to the built-in catalog instead (so it ships for everyone, not just your install)? That needs a rebuild - see the [Developer Guide's engine section](Contributing#adding-a-search-engine), which also covers the engine object's JSON shape and the `template`/`custom`/`param` distinction.

## Next

- [Configuration](Configuration) to set your `default_engine` and enabled engines
- [Contributing / Developer Guide](Contributing) to open a PR adding a built-in engine
