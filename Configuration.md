# Configuration

Luma is configured through `config.toml` in the OS-standard app-config directory:

| OS | Path |
|---|---|
| Linux | `~/.config/luma/config.toml` |
| macOS | `~/Library/Application Support/dev.luma.app/config.toml` |
| Windows | next to `luma.exe`, typically `%LOCALAPPDATA%\Luma\config.toml` |

Windows is the one platform where this isn't a fixed system folder - Luma keeps its config portable, next to whichever copy of the executable is actually running. A one-time migration copies your config and themes over automatically the first time a newly-installed copy launches, if an older config exists at the previous fixed location.

### Contents

- [`shortcut`](#shortcut)
- [`browser_mode`](#browser_mode)
- [`locale`](#locale)
- [`close_spotlight_on_blur`](#close_spotlight_on_blur)
- [Other `[general]` flags](#other-general-flags)
- [`default_engine`](#default_engine)
- [Window settings](#window-settings)
- [`[search]`: engines and apps](#search-engines-and-apps)
- [Backup and restore](#backup-and-restore)
- [Recipes](#recipes)
- [Next](#next)

Edit it directly, or use the in-app Settings window (from the tray menu, or the link in the top-left of the main window) - both read and write the same file, and changes apply immediately, no restart needed (Settings broadcasts a change to any other open Luma window the moment you save one - see the [Developer Guide](Contributing#how-settings-apply-without-a-restart) if you're curious how). `main_window_size` is the one exception - it only takes effect the next time the main window opens, since a window can't resize itself the instant its config changes.

```toml
[general]
shortcut = "Alt+Space"           # global hotkey that toggles the spotlight
browser_mode = "system"          # "system" or "builtin"
default_engine = "Google"        # used when no !bang is typed
locale = "en"                    # "en", "nl", or any locale file you drop in
start_at_login = false
close_spotlight_on_blur = true
debug_logging = false
check_for_updates = true
show_spotlight_branding = false
disable_animations = false
frecency_ranking = false         # rank the engine/bang list by actual usage instead of config order

[appearance]
theme = "luma-default"           # a folder name under <config dir>/themes/
custom_css = ""                  # extra CSS appended after the theme

[window]
spotlight_width = 640
spotlight_position = "center"    # "top-center", "center", or "custom"
main_window_size = "roomy"       # "compact", "default" (labeled "Standard" in Settings), or "roomy" - "roomy" is the default

[search]
enabled_builtin_engines = ["Google", "Local", "Open"]
custom_engines = []
custom_apps = []

[frecency]
bang_usage = {}                  # populated automatically once frecency_ranking is on - not meant to be hand-edited
```

## `shortcut`

Click the shortcut field in Settings and press your combo - Luma records it for you. Any combination of modifier keys plus one key works, for example `Alt+Space` or `Ctrl+Shift+K`.

## `browser_mode`

- `"system"` (default) - search results open in your default OS browser, same as clicking a normal link.
- `"builtin"` - results open in Luma's own webview window instead, with a minimal back/forward/reload bar. This uses the OS's native webview (WebView2 on Windows, WKWebView on macOS, WebKitGTK on Linux) rather than a bundled browser engine.

## `locale`

Which translation Luma's interface uses. Ships with `"en"` and `"nl"`; switch it live from Settings' Language section, no restart needed. See [Community Translations](Community-Translations) for how to add another one.

## `close_spotlight_on_blur`

When `true` (default), clicking away from the spotlight or switching apps hides it automatically, like macOS Spotlight. Set `false` if you'd rather it stay open until you press the shortcut again or hit `Esc`.

## Other `[general]` flags

- `debug_logging` - the master switch for Luma's advanced logging system. Off (default), nothing is recorded anywhere - not the in-app debug console, not the log file on disk, not even in memory. Turn it on and Luma starts keeping a detailed, timestamped log of what it does, both live in the Settings page's debug console (hold `Shift+L` to reveal it) and in a rotating file on disk. See [Logging and Diagnostics](Logging-and-Diagnostics) for the full format and what gets logged.
- `check_for_updates` - silently checks GitHub Releases on launch and shows an "Update available" banner. Settings' "Check for updates" button works regardless of this setting.
- `show_spotlight_branding` - shows a small "LUMA." wordmark above the spotlight bar.
- `disable_animations` - turns off the spotlight and main-window entrance animation.
- `frecency_ranking` - off by default. When on, Luma counts every `!bang`/`@bang` you actually type and reorders the engine/bang list - built-in, custom, and plugin bangs alike - most-used first. See [Bangs and Search Engines](Bangs-and-Search-Engines#rank-by-usage) for details.

## `default_engine`

The engine used when you type a plain query with no `!bang`. Must match a name in the engine list - see [Bangs and Search Engines](Bangs-and-Search-Engines).

## Window settings

- `spotlight_width` is in pixels - the visible width of the pill itself (the window itself is somewhat wider, to leave room for the pill's glow).
- `spotlight_position` is `"center"` (default), `"top-center"` (near the top of the screen), or `"custom"` - a point you clicked with Settings' "Pick position" overlay, stored in `spotlight_custom_x`/`spotlight_custom_y` as a fraction of your screen so it survives a resolution change.
- `main_window_size` picks the main window's dimensions, applied the next time it opens:

  | Value | Settings label | Size |
  |---|---|---|
  | `"compact"` | Compact | 620×460 |
  | `"default"` | Standard | 900×640 |
  | `"roomy"` | Roomy (default) | 1125×800 |

  The config value `"default"` is a legacy name kept for backward compatibility with existing config files - it's shown as "Standard" in Settings since "Roomy" became the actual default. Changing it takes effect the next time the main window opens (not the spotlight, which always sizes itself from `spotlight_width`).

## `[search]`: engines and apps

- `enabled_builtin_engines` - which of the built-in catalog show up in the engine picker and respond to their `!bang`. Google, Local, and Open are on by default; everything else in `engines.json` can be turned on from Settings' "More search engines" list. See [Bangs and Search Engines](Bangs-and-Search-Engines).
- `custom_engines` - your own engines, added from Settings' "Search engines" section - no rebuild required.
- `custom_apps` - apps you pointed `!open` at by hand after it couldn't find them on its own. See [Bangs and Search Engines](Bangs-and-Search-Engines).

## Backup and restore

Settings → Advanced → "Backup & restore" moves your whole setup in or out of a file:

- **Backup settings (.toml)** - saves just `config.toml` - your engines, bangs, and preferences.
- **Full backup (.zip)** - saves `config.toml` plus your entire `themes/` and `plugins/` folders, zipped up.

Both backup buttons save automatically, no file dialog: an overwritten copy always lands on your Desktop, and a timestamped copy is archived under `<config dir>/backups/`, which keeps only the 6 most recent archives per type and deletes older ones automatically.

- **Restore from file…** - still asks you to pick a file, since restoring needs you to choose which backup. Accepts either kind: a `.zip` full backup or a plain `.toml` config file, and Luma figures out which from the extension. Restoring overwrites your current config (and, for a `.zip`, your installed themes and plugins) and reloads Settings.

Handy for moving to a new machine, or just keeping a copy before you go tinkering.

## Recipes

A few combinations of the settings above, for common preferences:

**Minimal, no branding, no animation** - a plain search bar with nothing extra:
```toml
show_spotlight_branding = false
disable_animations = true
```

**Stays open until dismissed** - useful if you tend to alt-tab mid-search:
```toml
close_spotlight_on_blur = false
```

**Keyboard-only, narrow spotlight, centered near the top:**
```toml
spotlight_width = 480
spotlight_position = "top-center"
```

**Everything visible, `builtin` browser so results never leave Luma:**
```toml
browser_mode = "builtin"
main_window_size = "roomy"
```

**Smallest footprint, launcher-only feel** - if you mostly live in the spotlight and rarely open the main window:
```toml
main_window_size = "compact"
close_spotlight_on_blur = true
```

All of these are also reachable from Settings directly - editing `config.toml` by hand is never required, just sometimes faster if you're changing several fields at once.

## Next

- [Theming](Theming) to restyle the app
- [Bangs and Search Engines](Bangs-and-Search-Engines) for the full engine list and schema
- [Logging and Diagnostics](Logging-and-Diagnostics) for what `debug_logging` actually does
- [Contributing / Developer Guide](Contributing) if you're wondering how any of this is wired up internally
