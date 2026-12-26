# Changelog

All notable changes to **kiro-sway** are documented here.
Format: one dated entry per day (`YYYY.MM.DD`), newest first.

## 2026.12.26

### Super + Ctrl + Shift + V: Virtual Machine Tweak Tool

- **What Changed:** Super + Ctrl + Shift + V opens the Virtual Machine Tweak Tool (Erik), next to G for the Gaming Tweak Tool, the same key on every Kiro
  desktop. With Virtual Machine Tweak Tool Premium installed it opens Premium.
- **Technical Details:** the key was free here. New users get it; existing users keep their own configuration.
- **Files Modified:** `60-keybindings`, `keybindings.txt`, `CHANGELOG.md`

## 2026.12.21

### What Changed
- **Super+Ctrl+Space opens the Variety wallpaper selector**, the same key as on ohmychadwm, every X11 TWM
  and the full desktops (Erik: "should be on all wayland"). Alt+W no longer opens it: Super+Ctrl+Space is the
  only selector key now. Ctrl+Alt+W (fastfetch-tweak-tool) is unchanged.
- Super+Ctrl+Space was `focus mode_toggle`; that key is gone, not moved (Erik).

### Files Modified
- `etc/skel/.config/sway/config.d/60-keybindings`
- `etc/skel/.config/sway/keybindings.txt`

## 2026.12.20

### What Changed
- **Super+Ctrl+Shift+G opens the Gaming Tweak Tool.** The key runs `gaming-tweak-tool`; when the paid Premium is installed the same command opens Premium. It sits next to Super+Ctrl+S (kiro-keybindings) and is listed in the keybindings cheatsheet.

### Technical Details
- Added in the same syntax as the existing `kiro-keybindings` (Super+Ctrl+S) binding, directly after it; no existing Super+Ctrl+Shift+G binding was present. Cheatsheet line: `super + ctrl + shift + g  gaming-tweak-tool (Steam, GameMode, game tweaks)`.

### Files Modified
- `etc/skel/.config/sway/config.d/60-keybindings`, `etc/skel/.config/sway/keybindings.txt`

## 2026.12.08

### What Changed
- **Own "Kiro Sway" login entry.** It creates the config folder at login when it is missing (a desktop installed after the user was made never got it from skel), and the plain upstream entry is hidden by a pacman hook.
- Keys from ohmychadwm; app menu with leftwm's rofi launcher; pavucontrol tiles.
- Keyboard follows the layout picked in the installer; workspace keys use keycodes and work on Belgian AZERTY.
- Reload closes the old waybar and no longer starts a second swaybg; Super+Ctrl+L opens the lock-screen wallpaper picker.

### Technical Details
- Promoted from the testing twin kiro-sway-nemesis (a0efb95): its tested files copied in, not merged, so the twin's docs and package name stay there.
- Recipe (KIRO-PKG-BUILD-APPS): the `usr/` copy step and a new `kiro-sway.install` (hide step).
- Tested on the twin on picard and riker (logins as new and existing users, break test, ATT install test 2026-12-08).

### Files Modified
- `etc/skel/.config/sway/config`
- `etc/skel/.config/sway/config.d/20-output`
- `etc/skel/.config/sway/config.d/40-autostart`
- `etc/skel/.config/sway/config.d/50-window-rules`
- `etc/skel/.config/sway/config.d/60-keybindings`
- `etc/skel/.config/sway/keybindings.txt`
- `etc/skel/.config/sway/rofi/colors.rasi`
- `etc/skel/.config/sway/rofi/launcher2.rasi`
- `etc/skel/.config/waybar/config-sway.jsonc`
- `usr/bin/kiro-sway-hide-upstream-session`
- `usr/bin/kiro-sway-session`
- `usr/share/libalpm/hooks/kiro-sway-hide-upstream-session.hook`
- `usr/share/wayland-sessions/kiro-sway.desktop`

## 2026.11.01

### The waybar clock follows the system language

**What Changed.** The clock in the bar showed English day and month names ("Sun 01 Nov") on every system, whatever language was chosen. It now uses the system's date format, so a French system shows "dim. 01 nov.". Found in the KiroTux language test on a French and a Japanese install.

**Technical Details.** waybar formats the clock with C++ `std::format`, which ignores the locale for `%a`/`%b` unless the format carries the `L` flag: `{:%a %d %b  %H:%M}` → `{:L%a %d %b  %H:%M}`. waybar takes the language from `LC_TIME`, which Calamares writes from the region chosen at install. Tested live on a wayfire install: `L` + `LC_TIME=fr_FR.UTF-8` gave "dim. 01 nov.", either one alone stayed English. Only `/etc/skel` changes, so existing users keep their own `~/.config/waybar` (run `skell` or add the `L` by hand).

**Files Modified.** `etc/skel/.config/waybar/config-sway.jsonc`, `CHANGELOG.md`

## 2026.10.23

### What Changed

- **Variety + recolour works on every wallpaper, with the right colours.** Same two fixes as kiro-wayfire 26.10-12:
  - The theme now uses **pywal16** (`python-pywal16`), the maintained fork of pywal. The old pywal 3.3 (archived
    upstream) gave up on flat wallpapers with few colours and then nothing was recoloured (about 1 in 25 Variety
    wallpapers). `set-theme.sh` is unchanged.
  - Alt+Shift+N, Alt+Shift+P, Alt+Shift+T and Alt+Shift+F wait 3 seconds instead of 1 before asking Variety for the
    new wallpaper: after 1 second Variety could still report the previous one, so the colours lagged one wallpaper
    behind. New installs only; existing users can change `sleep 1` to `sleep 3` in their `~/.config/sway/config.d/60-keybindings`.

### Technical Details

- pywal 3.3's imagemagick backend needs 16 distinct colours and exits 1 when it can't find them; `set-theme.sh` runs
  under `set -e`, so it stopped before waybar and the borders. The package dependency (KIRO-PKG-BUILD-APPS
  PKGBUILD) moves to `python-pywal16`, built from its AUR recipe into nemesis_repo. It `provides`/`conflicts`
  `python-pywal`, so an update replaces the old package. Both fixes were tested on wayfire on bare metal.

### Files Modified

- `etc/skel/.config/sway/config.d/60-keybindings`

## 2026.10.10

### What Changed
- Source repo moved from `~/KIROTUX/kiro-sway` to `~/KIRO/kiro-sway` and its recipe to `~/KIRO-PKG-BUILD-APPS/kiro-sway`: ATT installs it from nemesis_repo, so it is a Kiro package, not KiroTux-only. Paths and links in the docs follow. The package itself is unchanged.

### Files Modified
- `CLAUDE.md`, `CHANGELOG.md`

## 2026.09.05

### What Changed
- **Print now leaves a file behind.** The screenshot binds ran `grim … | wl-copy`, which put the
  image on the clipboard and nowhere else — no file, no notification, so the key looked dead next to
  chadwm's scrot bind that writes into `~/Pictures`. Both binds now call the shared
  `kiro-screenshot region` / `kiro-screenshot screen`, which saves a timestamped PNG in
  `~/Pictures/Screenshots`, still copies to the clipboard, and notifies with a thumbnail.

### Technical Details
- The helper is `/usr/bin/kiro-screenshot`, shipped by `kiro-wayland-dotfiles` — already a dependency
  of this package. The same clipboard-only line had been copy-pasted into twelve editions, so it now
  lives in exactly one place instead of being fixed twelve times.
- `sway/config.d/60-keybindings`: `bindsym Print exec kiro-screenshot region`.
- **Build `kiro-wayland-dotfiles` first**: it provides the binary this edition's binds call.

### Files Modified
- `etc/skel/.config/sway/config.d/60-keybindings`
- `etc/skel/.config/sway/keybindings.txt`

## 2026.07.07

### Keyboard: US default + Alt+Shift layout toggle

**What Changed**
- Flipped the layout order `be,us` → **`us,be`**: US QWERTY is now the default at login, Belgian AZERTY the secondary layout.
- Added **`grp:alt_shift_toggle`** to the xkb options (now `grp:alt_shift_toggle,compose:caps`) so **Alt+Shift** switches `us`↔`be`. Before, the second layout was loaded but had no switch key — unreachable.

**Technical Details**
- `grp:alt_shift_toggle` matches the CachyOS Calamares reference (`keyboard/Config.cpp` defaults the group switcher to it when a second layout exists). `compose:caps` (Caps = Compose) unchanged. `xkb_layout` / `xkb_options` in `config.d/10-input`.

**Files Modified**
- `etc/skel/.config/sway/config.d/10-input`

## 2026.07.02

### What Changed
- **Moved `/etc/dconf/profile/user` + `/etc/dconf/db/local.d/00-kiro.conf` to
  `kiro-wayland-dotfiles`.** All 9 Kiro Wayland editions had shipped identical copies of these
  files, which conflicted in pacman whenever two editions were installed on the same machine.
  Settings unchanged — now owned once in the shared package (already a dependency here).

### Files Modified
- `etc/dconf/` (removed, moved to `kiro-wayland-dotfiles`)

## 2026.07.01

### What Changed
- **Added Variety wallpaper-rotator autostart + keybinds.** `variety` (configured by
  `kiro-variety-config`) now autostarts alongside the existing static `swaybg` wallpaper. Ported
  the ohmychadwm `keybindings.txt` scheme (Mod1+N/P/T/F/arrows/Up/Down/W): next/previous/trash/
  favorite/pause/resume/selector, plus Mod1+Shift+N/P/T/F/U combos that also trigger this
  edition's `set-theme.sh` pywal recolor (waybar/mako/`config.d/35-colors`). `variety` +
  `kiro-variety-config` added to `depends=()`.

### Technical Details
- sway's `exec` treats a bare `;` as its own command separator, so the recolor combos are wrapped
  in `exec sh -c '...; ...'` (matching how other multi-step sway commands in this file avoid the
  ambiguity), rather than chaining bare `exec cmd1; exec cmd2` as an early draft did.
- Verified no existing `Mod1+`(alt) binds collided with the new letters/arrows before adding (only
  `Ctrl+Mod1` combos existed on those keys).

### Files Modified
- [etc/skel/.config/sway/config.d/60-keybindings](etc/skel/.config/sway/config.d/60-keybindings)
- [etc/skel/.config/sway/config.d/40-autostart](etc/skel/.config/sway/config.d/40-autostart)
- [etc/skel/.config/sway/keybindings.txt](etc/skel/.config/sway/keybindings.txt)
- [../KIROTUX-PKG-BUILD/kiro-sway/PKGBUILD](../KIROTUX-PKG-BUILD/kiro-sway/PKGBUILD)

## 2026.06.30

### What Changed
- **Moved shared dotfiles into the new `kiro-wayland-dotfiles` base** — mako, hyprlock/hypridle,
  and the waybar `colors.css`/`style.css` now come from that package (resolves the cross-edition
  file conflict, e.g. kiro-hyprland ↔ kiro-river both owning `~/.config/mako/config`). This edition
  now ships only its `waybar/config-<wm>.jsonc` and launches `waybar -c` against it.
- **Initial config package** for the Kiro sway edition — the rock-solid i3-style tiler of the
  KIROTUX Wayland line. Ships the same waybar + mako + swaybg shell as kiro-hyprland, so the look
  and feel match the Hyprland edition; the SUPER keybind grammar is ported onto sway's i3 vocabulary.
- **Fixed waybar appearing ~25s late at login** — `config.d/40-autostart` now launches
  `env GTK_A11Y=none waybar`, skipping the at-spi accessibility bus that stalled the GTK bar before
  it painted (same fix applied across the Wayland line; first found on kiro-river).
- **swayfx as the shipped compositor** — the eye-candy sway fork (blur, rounded corners, shadows,
  dim-inactive) so the edition stays visually in step with hyprland/wayfire. Config-compatible with
  upstream sway; plain `sway` is a one-line `depends` swap.
- **Native waybar workspaces** — sway's `sway/workspaces`/`sway/mode`/`sway/window` modules work
  natively (the gap wayfire had to paper over with `wlr/taskbar`).
- **pywal theming** — one wallpaper drives every colour: `set-theme.sh` runs pywal at login and
  fans the palette out to waybar, mako, and sway's window borders, then live-reloads each.

### Technical Details
- `etc/skel/.config/sway/config` is a thin entrypoint (variables + `include config.d/*`); the real
  config is the modular `config.d/*` split modelled on the EndeavourOS Sway layout: `10-input`,
  `20-output`, `30-appearance` (swayfx effects — ignored by plain sway), `35-colors`
  (pywal-regenerated), `40-autostart`, `50-window-rules`, `60-keybindings`.
- Keybinds in i3 grammar (`bindsym`): app launchers (CTRL+ALT + SUPER+F1..F12), arrows for
  focus/move, h/j/k/l for resize, `workspace number 1..10`, scratchpad, `autotiling` for automatic
  split direction. `kiro-keybindings` on SUPER+CTRL+S.
- **Shell ported from kiro-hyprland** — `waybar/config.jsonc` keeps the same layout with native
  sway modules; `mako/config` + `style.css` carry Tokyo Night defaults, overwritten at login by pywal.
- **Lock pipeline** = hyprlock + hypridle, reusing kiro-hyprland's `hyprlock.conf` + the
  betterlockscreen blur cache (matches kiro-wayfire for cross-edition consistency).
- `set-theme.sh` (pywal) — regenerates `waybar/colors.css`, rewrites the mako colour lines and the
  sway `config.d/35-colors` block, then SIGUSR2-reloads waybar + `makoctl reload` + `swaymsg reload`.
- Everything from `extra` + chaotic-aur (`swayfx`) — **nothing built into `nemesis_repo`**.

### Files
- `etc/skel/.config/sway/config` + `config.d/{10-input,20-output,30-appearance,35-colors,40-autostart,50-window-rules,60-keybindings}`
- `etc/skel/.config/sway/{keybindings.txt,bg/kiro.jpg,scripts/set-theme.sh,scripts/import-gsettings.sh}`
- `etc/skel/.config/waybar/{config.jsonc,style.css,colors.css}`
- `etc/skel/.config/mako/config`
- `etc/skel/.config/hypr/{hyprlock.conf,hypridle.conf}`
- `README.md`, `CLAUDE.md`, `up.sh`, `setup.sh`, `.gitignore`, `kiro.jpg`

### Not yet verified
- The sway config is **not validated on a real sway/swayfx boot** (not installed on the build box) —
  run `sway --validate` on a real session before/at first ISO test, same caveat niri/wayfire carried.
  In particular confirm the swayfx `layer_effects` syntax and that swayfx tracks the live sway version.
- `kiro-keybindings` / `/kiro-create-keybindings` still need **sway** added to their WM-detection
  table (known gap, same one Hyprland/niri/wayfire hit).
