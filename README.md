# theme_eva

My **Sway** dotfiles for Ubuntu, themed after **Neon Genesis Evangelion**: a near-black background, EVA-01 purple and neon green, and EVA-02 red.

## Screenshots

**Desktop with Waybar**

![Desktop](screenshots/desktop.png)

**Rofi launcher**

![Rofi](screenshots/rofi.png)

## What's inside

| Folder | Contents |
|---|---|
| `sway/` | Sway config: keybindings, gaps, borders, window colors and wallpaper |
| `waybar/` | Top bar: `config.jsonc` (modules) and `style.css` (look) |
| `rofi/` | App launcher: the `eva-dark.rasi` theme |

Each folder follows the **GNU Stow** layout and mirrors `$HOME`. For example, `sway/.config/sway/config` goes to `~/.config/sway/config`.

`sway/.config/sway/config_backup` is Sway's default config, kept for reference.

## Installation

```bash
sudo apt install sway waybar rofi foot grim slurp wl-clipboard brightnessctl pavucontrol stow fonts-inter

git clone https://github.com/bribasgarcia/theme_eva ~/dotfiles
cd ~/dotfiles
stow sway waybar rofi
```

Then reload Sway with `Super + Shift + C`.

> Some paths are hardcoded for the user `bia` (`/home/bia/.config/...`) in the `$menu` line and in the Waybar `exec_always`. On another machine, change them to `~/.config/...`.

## Sway

- **Keyboard:** `br` layout, `abnt2` variant
- **Terminal:** `foot`
- **Launcher:** `rofi` with the `eva-dark` theme and the prompt `୨୧ ♡ SAKURA MENU ♡ ୨୧`
- **Gaps:** 8 px inner and 5 px outer
- **Borders:** 1 px, with `smart_borders` on
- **Bar:** Waybar is started (or restarted) by `exec_always`

### Window colors

| State | Border | Background | Text | Indicator |
|---|---|---|---|---|
| Focused | `#8BE04E` green | `#5B2A86` purple | `#F2E9FF` | `#C8281E` red |
| Focused inactive | `#3A1F55` | `#1A1224` | `#B9A6D6` | `#3A1F55` |
| Unfocused | `#1A1224` | `#0D0A12` | `#7E6A99` | `#1A1224` |
| Urgent | `#C8281E` | `#C8281E` | `#FFFFFF` | `#E8562A` |

### Keybindings

`Super` is the Windows key (`Mod4`).

| Shortcut | Action |
|---|---|
| `Super + Enter` | Open the terminal (foot) |
| `Super + D` | Open the launcher (rofi) |
| `Super + Shift + Q` | Close the window |
| `Super + H/J/K/L` or arrows | Move focus |
| `Super + Shift + H/J/K/L` or arrows | Move the window |
| `Super + 1…0` | Go to workspace 1–10 |
| `Super + Shift + 1…0` | Send the window to workspace 1–10 |
| `Super + B` / `Super + V` | Split horizontally / vertically |
| `Super + S` / `W` / `E` | Stacking / tabbed layout / toggle split |
| `Super + F` | Fullscreen |
| `Super + Shift + Space` | Toggle floating |
| `Super + Space` | Switch focus between floating and tiled |
| `Super + A` | Focus the parent container |
| `Super + Shift + -` / `Super + -` | Send to scratchpad / show scratchpad |
| `Super + R` | Resize mode (`Enter` or `Esc` to exit) |
| `Super + Shift + C` | Reload the config |
| `Super + Shift + E` | Exit Sway |
| `Print` | Screenshot of a region (copied to the clipboard) |
| `Shift + Print` | Screenshot of the whole screen (copied to the clipboard) |
| Volume and brightness keys | `pactl` and `brightnessctl` |

## Waybar

A 42 px bar at the top. Every module uses the `♡ … ♡` format.

- **Left:** Sway workspaces
- **Center:** clock (`dd/mm · HH:MM`)
- **Right:** CPU, RAM, Wi-Fi (`wlp4s0`), volume (clicking opens `pavucontrol`) and battery (`BAT1`)

The bar has a `#0A0710` background, `#14101C` blocks with a purple `#7B3FB8` border, and the **Inter** font at 13 px. Each module has its own accent color: red, blue, green, yellow, orange and cyan. The active workspace is EVA-02 red (`#C8281E`).

> The network interface (`wlp4s0`) and battery (`BAT1`) names depend on the machine. To check yours, run `ip link` and `ls /sys/class/power_supply`.

## Rofi

The `eva-dark.rasi` theme opens a 600 px window with rounded corners, a purple border and a search field with a red border. The font is Inter 13.

| Name | Color |
|---|---|
| `bg` | `#0A0710` |
| `panel` | `#14101C` |
| `purple` | `#7B3FB8` |
| `deep-purple` | `#2A1840` |
| `red` | `#C8281E` |
| `soft-red` | `#FF5A4E` |
| `green` | `#8BE04E` |
| `white` | `#EDE6FF` |
| `muted` | `#8C7FA8` |

## Wallpaper

![Evangelion wallpaper](sway/.config/sway/wallpaper/eva5.jpg)

The wallpaper is official Evangelion artwork: the pilots in their plugsuits (Asuka in red, Shinji in the center) with EVA-01 on the right, over a red and black background. The theme's palette comes from it.

The file is at `sway/.config/sway/wallpaper/eva5.jpg`. With `stow sway`, it goes to `~/.config/sway/wallpaper/eva5.jpg`, which is the path used in the `config`:

```
output * bg ~/.config/sway/wallpaper/eva5.jpg fill
```

To use another image, just change the path on that line.
