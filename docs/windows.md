# Windows desktop setup

Pellin for Windows ships as a per-user installer and is verified in daily
use. Speech recognition runs on the computer. The installer bundles the
recommended speech model, so setup works offline; after that, the app
connects only to check GitHub for a newer version (and download it when
you approve) or to download a model you choose.

## Install

1. Download **Pellin-Setup.exe** from the
   [latest release](https://github.com/joenayer/flow-releases/releases)
   (the current desktop version, 2.3.16, is in the
   [2.3.15 release](https://github.com/joenayer/flow-releases/releases/tag/android-v2.3.15)).
2. Run it. The installer is per-user and needs no administrator access.
   It is unsigned, so Windows SmartScreen will warn — choose
   **More info → Run anyway**.
3. Pellin installs to `%LOCALAPPDATA%\Programs\Pellin` and can start at
   login. Allow microphone access when Windows asks.

Allow about 2 GB of free space for the app and its bundled model.

## Files

Settings, history, logs, and downloaded models live under
`%LOCALAPPDATA%\Pellin` — settings in `config\settings.json`, history in
`history\history.jsonl`. These are local files, not encrypted application
storage: your Windows account, device security, and backup software
affect who can read them. See [Privacy](../PRIVACY.md).

Installs from before the Pellin rename keep their data under the legacy
`%LOCALAPPDATA%\flow-linux` folders; the app reads those and migrates
copies non-destructively.

## Shortcuts

Default shortcuts (change them in Settings):

| Action | Shortcut |
| --- | --- |
| Hold to dictate | `Alt+W` |
| Toggle hands-free | `Alt+E` |
| Command mode | `Alt+G` |
| Paste last transcript | `Alt+B` |
| Copy last transcript | `Alt+C` |
| Cancel | `Esc` |

Rebind any shortcut that conflicts with an app or a Windows feature.

Command mode starts with "hey flow". Supported commands include "new
line", "new paragraph", "press enter", "delete last word", "undo",
"select all", "date", "time", "type …", "spell …", "shout …", and
"small …". Text and key actions go through the Windows typing backend,
and delivery into Electron apps (such as T3) is verified after sending.
If typing does not land in a particular app, use the app's Copy control
and paste manually.

## Speech models

The full installer bundles the recommended model. Seven models are
available in Settings → Speech model, with Parakeet v3 the recommended
default; extra models download on demand, each verified against a pinned
checksum before it is activated.

## Uninstall

Uninstall from **Windows Settings → Apps**. Uninstalling removes the
program. Your settings, history, and models under
`%LOCALAPPDATA%\Pellin` stay on the computer unless you delete that
folder yourself.

## Building from source

The Windows app is the same Python/PySide6 codebase as Linux. Day-to-day
development happens in the project's private working repository; this
public repository carries the published source snapshot per release.
