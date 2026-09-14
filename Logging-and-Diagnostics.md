# Logging and Diagnostics

Luma has an advanced logging system for tracking down bugs - off and completely inert by default, so it costs nothing until you need it.

## Turning it on

Set `debug_logging = true` in `config.toml` (see [Configuration](Configuration)), or hold `Shift+L` on the Settings page to reveal a hidden debug section with a toggle. Either way it applies immediately, no restart.

This one flag is the master switch for the whole system. When it's off, **nothing is recorded anywhere** - not in memory, not to the live console, not to the log file on disk. Luma still prints its own startup/shutdown lines to stderr if you're running it from a terminal, but that's a separate, always-on trace independent of this setting - it isn't the advanced logging system and isn't written anywhere.

## What you get once it's on

- **A live debug console** in the Settings page's debug section - every logged event appears there as it happens, newest at the bottom, with collapsible sections so you're not scrolling past sysinfo on every glance.
- **A live system/process panel** alongside it: Luma's own build version and commit, PID, memory usage (both Luma's own process and, on platforms that expose it, its full process tree), process uptime, total/used system memory, OS and version, the config directory path, the log file's path and current size, and the state of a few settings (shortcut, browser mode, active theme) so a bug report captures the setup it happened in without extra back-and-forth.
- **A rotating log file** on disk at `<config dir>/logs/luma.log` - see [Configuration](Configuration) for what `<config dir>` is on your platform. Once it reaches 5 MB, it's rotated to `luma.log.old` (which is overwritten next time) and a fresh `luma.log` starts.
- **An in-memory ring buffer** of the last 2000 entries, which is what actually feeds the live console and what `get_debug_log` returns - independent of the file, so the console still shows recent history even before anything's been flushed to disk.

Each line looks like:

```
[2026-03-14T09:32:07.441Z] [INFO ] [rust] theme css applied (11574 chars)
```

Timestamp (UTC, ISO 8601), level (`INFO`/`WARN`/`ERROR`/`DEBUG`, padded to five characters), source (`rust` for the backend, or a frontend module name for events logged from JS), then the message.

## Using it for a bug report

- **Copy the log** - the debug console has a copy button that grabs the current buffer as text, ready to paste into an issue.
- **Reveal the log file** - Settings has a button that opens your file manager straight to `luma.log`, for when you need the full rotated history rather than just the last 2000 lines.
- **Clear the log** - wipes the in-memory buffer (not the file on disk) so a fresh repro isn't buried in old noise.

## What to look for

If you're trying to narrow down a bug yourself before reporting it:

- Turn logging on, reproduce the problem once, then immediately copy the log rather than digging through the file - the in-memory buffer is exactly what happened this session, with nothing older mixed in.
- `ERROR` lines are almost always the direct cause; `WARN` lines nearby are often the actual root cause of an `ERROR` a moment later.
- The timestamp lets you line the log up against what you were doing - useful if the bug only happens after a specific action, since you can find that action's moment and read forward from there.
- The system/process panel is worth including even for a problem that looks purely visual (a theme rendering wrong, say) - the active theme and settings state it captures often turns out to matter.

## For contributors

<details>
<summary><b>Logging from code</b> (click to expand) - how the logging system is wired internally, for anyone working on Luma itself.</summary>

Backend code logs through `crate::logging::{info, warn, error, debug}` (in `src-tauri/src/logging.rs`), which both prints to stderr unconditionally and, when `debug_logging` is on, pushes into the ring buffer, the live console (via a `luma://log` event), and the log file. Frontend code calls the `log_client_event` command, or the small wrapper `src/debug-log.js` exposes as `window.LumaDebugLog.record(level, message)` - that's what the `dlog()` helpers in `main.js`/`settings.js` call. See [Contributing](Contributing) for where everything else lives.

</details>

## Next

- [Configuration](Configuration) for the `debug_logging` flag and the config directory paths
- [Contributing](Contributing) for the source layout