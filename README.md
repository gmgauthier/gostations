# GoStations
### console based radio station selector and player

This is a port of a Python script called "radiostations". It is a simple console
tool that searches [radio-browser.info](https://www.radio-browser.info/), puts
stations into a menu, and plays the one you pick with your local console stream
player.

This GitHub repository hosts **release artifacts only** (multi-platform
binaries, install scripts, and checksums). It is **not** a full source mirror.

- Releases: <https://github.com/gmgauthier/gostations/releases>
- Current version documented here: **v2.1.5** (check [Releases](https://github.com/gmgauthier/gostations/releases) if a newer tag exists)

## Requirements

- OS: Linux or macOS (Windows via the installers or WSL)
- Recommended player: `mpv` (with `--no-video`). Alternatives (`mpg123`, `mplayer`, `mpvnet.exe`, etc.) can be configured in the ini file.

## Install

The easiest way is the one-liner installer attached to each GitHub release.

### Linux / macOS

```bash
curl -L https://github.com/gmgauthier/gostations/releases/download/v2.1.5/gostations-install.sh \
  | VERSION=2.1.5 bash
```

### Windows (PowerShell) / macOS / Linux with PowerShell

```powershell
$env:VERSION="2.1.5"; irm https://github.com/gmgauthier/gostations/releases/download/v2.1.5/gostations-install.ps1 | iex
```

The installer:

- Detects your OS and architecture.
- Downloads the matching `gostations-OS-ARCH-vX.Y.Z.tar.gz` (verifies checksum when possible).
- Installs the binary to `~/.local/bin/gostations` (`.exe` on Windows).
- Prints `PATH` advice if needed and runs `gostations -v`.

After installation, just run `gostations`. On first launch it creates a default
`radiostations.ini` under `$XDG_CONFIG_HOME/gostations/` (usually
`~/.config/gostations/radiostations.ini`) if none exists.

## Usage

### TUI (default)

`gostations` (no arguments) launches the modern Bubble Tea UI:

- If you have any **favorites**, they are loaded first as the initial list (title: "Your Favorites"; entries marked ★).
- Otherwise a broad default search is performed against radio-browser.info.
- Type to filter the visible list (filter activates automatically).
- While filtering, press **Enter** to perform a fresh server-side search (replaces the list; favorites still get ★).
- **f** / **F** — toggle favorite (★) on the selected station. While the filter is active these keys type into the filter instead (so names like WFMT work).
- Arrow keys / vim keys — navigate.
- **Enter** on a station — switch to the dedicated playback view.
- **q** or **Ctrl+C** — quit.

### Playback view

A compact, Winamp-inspired screen:

- Large "NOW PLAYING" viewer area showing live streamed metadata (station + song titles delivered over mpv JSON IPC).
- A vertical volume bar to the right of the metadata.
- Keyboard-driven on-screen controls:
  - `←` / `→` (or `h`/`l`) — skip back/forward.
  - `↑` / `↓` — volume up/down (per-favorite volume is restored when starting a favorited station; changes are saved for that favorite).
  - `m` / `M` — mute / unmute.
  - `Space` or `p` / `P` — play / pause.
  - `s` / `S` / `x` / `X` — stop playback and return to the station list.
- `q` quits the whole app.

Playback runs in the background; the TUI stays responsive.

### CLI subcommands (scripting)

```
gostations find   [-n name] [-c country] [-s state] [-t tags] [-x] [-j]
gostations play   [-n name] [-c country] [-s state] [-t tags] [-x] [url]
gostations fav    list | add | del ...
gostations -v
gostations --legacy          # force the classic wmenu UI
```

Global search flags (`-n`/`-c`/`-s`/`-t`/`-x`) are accepted by `find`, `play`,
and `fav add|del`.

- `find` — search and print results (`-j`/`--json` for machine-readable).
- `play` — play the first match (or a direct URL). Uses the player + options from the ini.
- `fav list` — show your favorites (1-based index, stable sort by name).
- `fav add` — add by search flags or direct URL.
- `fav del` — remove by 1-based index (from `fav list`), search flags, or direct URL.

Examples:

```bash
gostations find -c "United Kingdom" -t "news" -j
gostations play -c Gambia
gostations play http://stream.example.com/radio.mp3
gostations fav list
gostations fav add -n "WFMT"
gostations fav del 3
gostations fav del http://...
```

Run `gostations <subcommand> -h` or `gostations -h` for full flag details.

### Legacy UI

Pass `--legacy` to use the old wmenu-based menu. Playback still uses the modern
player backend under `--legacy`.

## Configuration

The ini file is at `$XDG_CONFIG_HOME/gostations/radiostations.ini` (falls back
to `~/.config/gostations/radiostations.ini`). A default is generated on first
run if missing.

Notable keys:

- `player.command=mpv`
- `player.options=--no-video`
- `radio_browser.api=...` (point at a mirror if desired)
- `menu_items.max=9999`

Favorites are stored as JSON (`favorites.json`) in the same directory. The TUI
prefers loading favorites first when any exist.

Per-favorite volume preferences are also stored in the same `favorites.json`
file (only for stations you have explicitly favorited). When you start playback
for a favorited station, its last-used volume is restored (falling back to the
global last volume or the default). Volume changes while playing a favorite are
persisted for that station. Non-favorites always use the global last volume.

### Windows notes

MPV on Windows tends to open a GUI (or "pseudo-gui") window. A minimized
`mpv.conf` helps:

```ini
[default]
terminal=yes
audio-display=no
video=no
force-window=no
window-minimized=yes
idle=yes
```

Put that file at `%USERPROFILE%\AppData\Roaming\mpv.net\mpv.conf`.

Make sure `gostations.exe` is on your `%PATH%`, then set the player in
`radiostations.ini`:

```ini
[DEFAULT]
radio_browser.api=all.api.radio-browser.info
player.command=mpvnet.exe
player.options=--no-video
menu_items.max=9999
```
