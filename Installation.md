# Installation

## Download a prebuilt binary

Grab the latest build from the [Releases page](https://github.com/LegacyHeaven/luma/releases) - one file per platform, no installer:

| Platform | File |
|---|---|
| Linux (x86_64) | `luma-linux-x64` |
| macOS (Apple Silicon) | `luma-macos-arm64` |
| macOS (Intel) | `luma-macos-x64` |
| Windows (x86_64) | `luma-windows-x64.exe` |

### Linux / macOS

Mark it executable, then run it:

```bash
chmod +x luma-linux-x64
./luma-linux-x64
```

macOS binaries aren't notarized (that costs an Apple developer account), so the first time you open one, **right-click it and choose "Open"** instead of double-clicking, to get past Gatekeeper. After that first launch it opens normally.

On Linux, running it from somewhere like `~/Downloads` also triggers the same first-run install step described below for Windows - it copies itself to `~/.local/share/Luma/luma`, adds a `.desktop` entry (and a `~/Desktop` shortcut if that folder exists), and relaunches from there. macOS doesn't do this yet - the binary just runs from wherever it is.

### Windows

Double-click `luma-windows-x64.exe`. Windows SmartScreen may warn you about an unrecognized publisher on first launch - click "More info" then "Run anyway".

The first time you run it from somewhere like your Downloads folder, Luma copies itself into `%LOCALAPPDATA%\Luma\luma.exe`, adds a shortcut to your Desktop and Start Menu, and relaunches from there - a Discord-style first-run install, minus an actual installer. Every later launch (including from those shortcuts, or double-clicking a fresh download again) just runs the installed copy - nothing gets re-copied once it's there.

### Uninstalling

To uninstall on Windows or Linux, delete the installed copy (`%LOCALAPPDATA%\Luma` on Windows, `~/.local/share/Luma` on Linux) and its shortcut(s); on macOS, delete the binary itself. Luma keeps its config under your OS's normal app-config directory (see [[Configuration]]) either way, which you can remove separately if you want a totally clean slate.

## Troubleshooting

**Windows says "Windows protected your PC" (SmartScreen).** This is normal for a binary that isn't code-signed with an EV certificate - it's not a virus warning specific to Luma. Click "More info", then "Run anyway". It only appears once per downloaded file.

**macOS says the file is "damaged" or can't be opened.** You double-clicked instead of right-clicking. Delete the file, re-download, then right-click (or Control-click) it and choose "Open" - this shows an explicit Gatekeeper prompt with an "Open" button that a plain double-click never does.

**Your antivirus flags or quarantines the download.** Unsigned executables from a new publisher commonly trigger heuristic flags on Windows Defender and third-party AV. If you want to verify the file yourself before running it, build it from source instead (below) so you know exactly what went into the binary.

**Nothing happens when you launch it a second time from Downloads.** That's expected - the first run already relocated Luma to its installed location and relaunched from there. Use the shortcut it created (Desktop/Start Menu on Windows, the `.desktop` entry on Linux) instead of the original downloaded file.

**You want to move Luma to a different folder.** There's no supported "move" - uninstall (above) and then run a freshly downloaded binary from the location you want; it will reinstall itself there.

<details>
<summary><b>Building from source</b> (click to expand) - for contributors and anyone who wants to build it themselves instead of using a prebuilt binary.</summary>

You'll need:

- [Rust](https://rustup.rs) (stable)
- Node.js 18+ (only used to run the Tauri CLI - the app itself has no JS runtime dependency)
- On Linux, the platform packages from Tauri's [prerequisites guide](https://tauri.app/start/prerequisites/): `libwebkit2gtk-4.1-dev`, `libgtk-3-dev`, `libayatana-appindicator3-dev`, `librsvg2-dev`, `build-essential`

```bash
git clone https://github.com/LegacyHeaven/luma.git
cd luma
npm install
npm run dev     # run with hot reload
npm run build   # produce a release binary at src-tauri/target/release/luma
```

`npm run build` runs `cargo build --release` under the hood via the Tauri CLI. There's no installer-bundling step configured, so the output is a single binary you can run directly - the same thing the Releases page ships.

See [[Contributing]] for pre-PR checks and where things live in the codebase.

</details>

## Next

- [[Configuration]] to set your shortcut and browser mode
- [[Theming]] to change how it looks