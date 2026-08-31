# Configuration

Luma is configured through `config.toml` in the OS-standard app-config directory:

| OS | Path |
|---|---|
| Linux | `~/.config/luma/config.toml` |
| macOS | `~/Library/Application Support/dev.luma.app/config.toml` |
| Windows | `%APPDATA%\dev.luma.app\config.toml` |

Edit it directly, or use the in-app Settings window (from the tray menu, or the link in the top-left of the main window) - both read and write the same file, and changes apply immediately, no restart needed.

```toml
[general]
shortcut = "Alt+Space"           # global hotkey that toggles the spotlight
browser_mode = "system"          # "system" or "builtin"
default_engine = "Google"        # used when no !bang is typed
start_at_login = false
close_spotlight_on_blur = true

[appearance]
theme = "luma-default"           # a folder name under <config dir>/themes/
custom_css = ""                  # extra CSS appended after the theme

[window]
spotlight_width = 640
spotlight_position = "top-center"  # "top-center" or "center"
```

## `shortcut`

Any combination `tauri-plugin-global-shortcut` accepts: modifiers (`Control`/`Ctrl`, `Alt`/`Option`, `Shift`, `Super`/`Cmd`/`Command`, or the cross-platform `CommandOrControl`) joined with `+`, ending in one key (a letter, digit, `Space`, `F1`-`F24`, arrow keys, etc). Examples: `Alt+Space`, `CommandOrControl+Shift+K`, `Super+Space`.

The Settings window's shortcut field records this for you - click it and press your combo.

## `browser_mode`

- `"system"` (default) - search results open in your default OS browser, same as clicking a normal link.
- `"builtin"` - results open in Luma's own webview window instead, with a minimal back/forward/reload bar. This uses the OS's native webview (WebView2 on Windows, WKWebView on macOS, WebKitGTK on Linux) rather than a bundled browser engine.

## `close_spotlight_on_blur`

When `true` (default), clicking away from the spotlight or switching apps hides it automatically, like macOS Spotlight. Set `false` if you'd rather it stay open until you press the shortcut again or hit `Esc`.

## `default_engine`

The engine used when you type a plain query with no `!bang`. Must match a `name` in the engine list - see [[Bangs and Search Engines]].

## Window settings

`spotlight_width` is in pixels. `spotlight_position` is `"top-center"` (default, near the top of the screen) or `"center"` (vertically centered too).

## Engines aren't in `config.toml`

The search-engine list is compiled into the binary from `src-tauri/resources/engines.json`, not read from config at runtime. See [[Bangs and Search Engines]] for the schema and how to add your own.

## Next

- [[Theming]] to restyle the app
- [[Bangs and Search Engines]] for the full engine list and schema
