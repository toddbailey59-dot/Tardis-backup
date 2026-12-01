# tardis

One source of truth for the TARDIS desktop: a **theme generator** and a single
**control CLI**, replacing the palette copies and ad-hoc `qs ipc …` strings that
used to live in the Hyprland config, kitty, and the Quickshell shell.

## Layout

```
bin/tardis          the CLI (symlinked into ~/bin)
bin/welcome         welcome-window contents (kitty --class welcome)
theme/gen.py        palette -> Hyprland / kitty / QML generator
theme/palettes/     the palettes; each JSON is the whole theme
build/              reviewable copies of generated artifacts (tracked)
install.sh          symlink bin/tardis into ~/bin
```

## The palette pipeline

One file per theme under `theme/palettes/`. Applying one writes every surface:

| Output | Consumed by |
|---|---|
| `~/.config/hypr/theme.lua` | `require("theme")` in `doctor.lua` |
| `~/.config/kitty/theme.conf` | `include theme.conf` in `kitty.conf` |
| `~/.config/quickshell/tardis-shell/Palette.js` | `Settings.qml` (`import … as Palettes`) |
| `~/.local/state/tardis/current-theme` | the CLI's notion of "current" |

```sh
tardis theme list
tardis theme set midnight     # Hyprland + kitty + shell
tardis theme show
```

The Settings panel's theme buttons and `settingsSet theme` both call
`Settings.applyTheme()`, which runs `tardis theme generate`. So switching the
palette from inside the shell now recolors Hyprland borders/shadows and kitty
as well — the QML theme setting can no longer drift from the rest of the
desktop.

## The CLI

```sh
tardis shell launcher          # was: qs ipc -p … call tardis toggleLauncher
tardis shot region             # was: ~/bin/shot-window (did not exist)
tardis scratchpad              # was: ~/bin/toggle-scratchpad (did not exist)
tardis cam                     # front door via scrcpy phone mirror
tardis wp next
tardis welcome                 # was: ~/bin/welcome (did not exist)
tardis reload
tardis status
tardis doctor      # bind binaries exist, units healthy, theme files in sync
```

## Install

```sh
./install.sh
```

This only creates `~/bin/tardis`. It does not touch the live config; the
generator does that on first `tardis theme apply`.

## Backups

The project is included in `~/tardis-backup` (`config/tardis/`). `~/bin/tardis`
is a symlink into this repo, so the repo is the thing to restore.

This repo also has its own mirrors:

| Remote | Location |
|---|---|
| `origin` (fetch) | `rassilon:tardis.git` |
| `origin` (push) | Rassilon + `/home/doctor/backups/tardis.git` |
| `usb` | `/run/media/doctor/KINGSTON/Tardis-Stuff/tardis.git` |

`tardis push` pushes to `origin` and, when the KINGSTON drive is mounted, `usb`.
GitHub is not configured yet; once the empty repo exists, add it with:

```sh
git remote set-url --add --push origin https://github.com/toddbailey59-dot/tardis.git
```

## Front door cam

The doorbell is a Reolink **battery** model on USB power. Reolink does not
expose RTSP/ONVIF or a web UI on battery models, so `10.13.13.20:9000` stays
closed no matter what the PC does. `tardis cam` therefore mirrors the phone
instead:

```sh
tardis cam            # toggle a floating scrcpy window
tardis cam stop
tardis cam status
```

`SUPER + SHIFT + D` does the same. Requires `scrcpy` (which pulls
`android-tools`) and USB debugging authorised on the phone. The window rule
`tardis-cam` floats it bottom-right on the focused monitor.

A real local feed would need one of: a Reolink Home Hub (RTSP through the
hub), or 16–24 V doorbell wiring to enable Wired Power Mode (RTSP direct).

## Session services

Autostart is systemd, not a pile of `sleep`s. Units live in
`~/.config/systemd/user/` and are pulled in by `graphical-session.target`:

| Unit | Does |
|---|---|
| `tardis-shell.service` | Quickshell shell, `Restart=on-failure` |
| `tardis-hyprpaper.service` | hyprpaper + wallpaper pair applied on start/restart |
| `tardis-welcome.service` | welcome window, after the shell |
| `hyprpolkitagent.service` | vendor polkit agent (enabled) |
| `dunst.service` | **masked** — the shell owns notifications |

```sh
systemctl --user status tardis-shell
journalctl --user -u tardis-shell -f
tardis status            # includes the three unit states
tardis doctor            # catches binds pointing at missing binaries
```

Screen locking is manual (`SUPER + L`, `hyprlock`). No idle daemon is installed
on purpose; there is no auto-lock or lock-on-suspend.

## Next

- `tardis theme set` on a per-monitor basis is out of scope; palettes are global.
- Plugin manifest for the shell's panels (`panel`/`overlay`/`service` types) once
  the flat QML files get unwieldy.
