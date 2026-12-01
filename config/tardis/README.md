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

## The CLI

```sh
tardis shell launcher          # was: qs ipc -p … call tardis toggleLauncher
tardis shot region             # was: ~/bin/shot-window (did not exist)
tardis scratchpad              # was: ~/bin/toggle-scratchpad (did not exist)
tardis wp next
tardis welcome                 # was: ~/bin/welcome (did not exist)
tardis reload
tardis status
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

## Next

- Make the in-shell theme picker call `tardis theme set` so the QML theme
  setting can never drift from Hyprland/kitty again.
- Move autostart into `systemd --user` units under `graphical-session.target`
  (drops the `sleep 0.5/1/2/4` ordering and the `pkill hyprpaper` race).
- `tardis theme set` on a per-monitor basis is out of scope; palettes are global.
