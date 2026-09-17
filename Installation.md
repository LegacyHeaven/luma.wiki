# Installation

### Contents

- [Download a prebuilt binary](#download-a-prebuilt-binary)
- [Linux](#linux)
- [macOS](#macos)
- [Windows](#windows)
- [Uninstalling](#uninstalling)
- [Troubleshooting](#troubleshooting)
- [Building from source](#building-from-source)

## Download a prebuilt binary

Grab the latest build from the [Releases page](https://github.com/LegacyHeaven/luma/releases) - one file per platform, no installer:

| Platform | File |
|---|---|
| Linux (x86_64) | `luma-linux-x64` |
| macOS (Apple Silicon) | `luma-macos-arm64` |
| macOS (Intel) | `luma-macos-x64` |
| Windows (x86_64) | `luma-windows-x64.exe` |

Jump straight to your platform's section below for the exact first-run steps: [Linux](#linux), [macOS](#macos), [Windows](#windows).

## Linux

Mark it executable, then run it:

```bash
chmod +x luma-linux-x64
./luma-linux-x64
```

Running it from somewhere like `~/Downloads` triggers a first-run install step: Luma copies itself to `~/.local/share/Luma/luma`, adds a `.desktop` entry (and a `~/Desktop` shortcut if that folder exists), and relaunches from there - a Discord-style first-run install, minus an actual installer. Every later launch (including from that shortcut, or double-clicking a fresh download again) just runs the installed copy - nothing gets re-copied once it's there, which is why nothing visibly happens if you run the original downloaded file a second time.

If your antivirus flags or quarantines the download: unsigned executables from a new publisher commonly trigger heuristic flags. If you want to verify the file yourself before running it, [build it from source](#building-from-source) instead so you know exactly what went into the binary.

## macOS

macOS binaries aren't notarized (that costs an Apple developer account), so the first time you open one, **right-click it and choose "Open"** instead of double-clicking, to get past Gatekeeper, then confirm in the dialog that pops up. After that first launch it opens normally from then on.

If you double-click instead of right-clicking, macOS will say the file is "damaged" or can't be opened - it isn't actually damaged. Delete the file, re-download it, then right-click (or Control-click) it and choose "Open"; this shows an explicit Gatekeeper prompt with an "Open" button that a plain double-click never gives you.

macOS doesn't get the first-run relocate step Linux and Windows get (see their sections) - the binary just runs from wherever it is. There's no supported "move" either: to run it from a different folder, re-download it there and open it the same way.

## Windows

Double-click `luma-windows-x64.exe`. Windows SmartScreen may warn you about an unrecognized publisher on first launch - click "More info" then "Run anyway". This is normal for a binary that isn't code-signed with an EV certificate, not a virus warning specific to Luma; it only appears once per downloaded file.

The first time you run it from somewhere like your Downloads folder, Luma copies itself into `%LOCALAPPDATA%\Luma\luma.exe`, adds a shortcut to your Desktop and Start Menu, and relaunches from there. Every later launch (including from those shortcuts, or double-clicking a fresh download again) just runs the installed copy - nothing gets re-copied once it's there, which is why nothing visibly happens if you run the original downloaded file a second time; use the shortcut instead.

If your antivirus flags or quarantines the download: unsigned executables from a new publisher commonly trigger heuristic flags on Windows Defender and third-party AV. If you want to verify the file yourself before running it, [build it from source](#building-from-source) instead so you know exactly what went into the binary.

## Uninstalling

To uninstall on Windows or Linux, delete the installed copy (`%LOCALAPPDATA%\Luma` on Windows, `~/.local/share/Luma` on Linux) and its shortcut(s); on macOS, delete the binary itself. Luma keeps its config under your OS's normal app-config directory (see [[Configuration]]) either way, which you can remove separately if you want a totally clean slate.

## Troubleshooting

Platform-specific issues (SmartScreen, Gatekeeper, antivirus flags, "nothing happens on a second run") are covered in each OS's section above. A few that aren't tied to one platform:

**You want to move Luma to a different folder.** There's no supported "move" - uninstall (above) and then run a freshly downloaded binary from the location you want; it will reinstall itself there.

## Building from source

Want to build it yourself instead of using a prebuilt binary? See the [Developer Guide's dev environment setup](Contributing#dev-environment-setup).

## Next

- [[Configuration]] to set your shortcut and browser mode
- [[Theming]] to change how it looks
