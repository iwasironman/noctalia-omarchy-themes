# Omarchy Themes

Use [Omarchy](https://omarchy.org)'s themes in Noctalia: the 23 built-in
themes, plus the 400+ community themes on
[themes.omarchy.org](https://themes.omarchy.org) or any Omarchy theme repo.

> An unofficial plugin, not affiliated with or endorsed by Omarchy, Basecamp
> or 37signals. It downloads themes from Omarchy's public repos and
> themes.omarchy.org's public catalog.

Applying a theme:

- turns its `colors.toml` into a Noctalia palette (`~/.config/noctalia/palettes/Omarchy <Name>.json`,
  grouped under "Omarchy" in the palette picker) and selects it, so the shell and
  every enabled template (terminals, GTK, Qt, btop, compositor borders…) follow it;
- switches Noctalia to the theme's light or dark mode (optional);
- sets one of the theme's backgrounds, and plays its **intro** and **loop** the
  way Omarchy does, through `mpvpaper` (optional).

## Plugin

| Field | Value |
| --- | --- |
| ID | `iwasironman/omarchy-themes` |
| Entries | Panel: `browser`; bar widget: `button`; shortcut: `toggle`; launcher: `/omarchy`; service: `video` |

## Usage

- Open the browser from the bar widget, the control center tile, the launcher
  (`/omarchy tokyo`), or `noctalia msg panel-toggle iwasironman/omarchy-themes:browser`.
- The first time it opens it downloads Omarchy's themes (about 12 MB: colors
  and previews). A theme's wallpapers, intros and loops are fetched the first
  time you apply it.
- Click a card to apply it. Its picture button opens the theme's wallpapers:
  click one to set it (and the theme, if it isn't active). Badges mark
  wallpapers that play an intro or have a live loop.
- The **Community** tab lists the 400+ themes on
  [themes.omarchy.org](https://themes.omarchy.org): search by name, author or
  tag, filter by dark/light and color, sort by stars, date added, last update
  or name, and install with one click. You can also paste a themes.omarchy.org
  link, a theme name or a GitHub URL. The refresh button updates everything
  with git.

### Keybinds

The panel takes an optional view, so a compositor keybind can open each part
directly (Omarchy uses Super+Ctrl+T and Super+Ctrl+W for these):

```sh
noctalia msg panel-toggle iwasironman/omarchy-themes:browser themes      # theme picker
noctalia msg panel-toggle iwasironman/omarchy-themes:browser wallpapers  # active theme's wallpapers
noctalia msg panel-toggle iwasironman/omarchy-themes:browser community   # community themes
```

Examples, with `T` = `noctalia msg panel-toggle iwasironman/omarchy-themes:browser`:

| Compositor | Theme picker (wallpapers is the same with `W` / `wallpapers`) |
| --- | --- |
| Umbriel (`config.toml`, `[keybinds]`) | `"Mod+Ctrl+T" = { action = "spawn T themes", repeat = false }` |
| niri (`config.kdl`, `binds`) | `Mod+Ctrl+T { spawn-sh "T themes"; }` |
| Hyprland 0.55+ (`hyprland.lua`) | `hl.bind("SUPER + CTRL + T", hl.dsp.exec_cmd("T themes"))` |
| Hyprland before 0.55 (`hyprland.conf`) | `bind = SUPER CTRL, T, exec, T themes` |
| Sway / Scroll (`config`) | `bindsym $mod+Ctrl+t exec T themes` |
| Mango (`config.conf`) | `bind=SUPER+CTRL,t,spawn,T themes` |
| labwc (`rc.xml`, `<keyboard>`) | `<keybind key="W-C-t"><action name="Execute" command="T themes"/></keybind>` |

(Write the full command where `T` appears.)

Other actions, for keybinds and scripts:

```sh
noctalia msg plugin iwasironman/omarchy-themes:video all apply tokyo-night
noctalia msg plugin iwasironman/omarchy-themes:video all next        # or previous, random
noctalia msg plugin iwasironman/omarchy-themes:video all wallpaper-next   # or wallpaper-previous
noctalia msg plugin iwasironman/omarchy-themes:video all install aetheria # name, link or git URL
noctalia msg plugin iwasironman/omarchy-themes:video all remove aetheria  # a community theme
noctalia msg plugin iwasironman/omarchy-themes:video all update          # git-update everything
noctalia msg plugin iwasironman/omarchy-themes:video all stop-video
```

## How Omarchy themes map to Noctalia

The colors go through a Luau port of Omarchy's own resolver
(`omarchy-theme-color`), so legacy `color0`..`color15` themes, short names and
derived shades come out as they do on Omarchy. Themes older than `colors.toml`
are read from their `alacritty.toml`. Then:

| Noctalia | Omarchy |
| --- | --- |
| `primary` | `accent` |
| `secondary`, `tertiary`, `hover` | the theme's own ANSI colors, picked to differ in hue from the accent |
| `surface` / `on_surface` | `background` / `foreground` |
| `surface_container` | `lighter_background` |
| `outline_variant` | `muted` |
| `error` | `red` |
| terminal colors | exactly as Omarchy's alacritty template |

Omarchy keeps the built-in themes' media in separate repos
([backgrounds](https://github.com/omacom/omarchy-themes-backgrounds),
[intros](https://github.com/omacom/omarchy-themes-intros),
[loops](https://github.com/omacom/omarchy-themes-loops)); a theme's own
`backgrounds/`, `backgrounds/intros/` and `backgrounds/loops/` are read too.
Loops stop on battery unless you allow them, as on Omarchy. Themes with a
`hardware` file are only listed on matching machines.

Only data is read from a theme (colors, images, videos). Nothing a theme ships
is run or copied into another app's config, so the Lua, terminal and VS Code
files Omarchy also strips from cloned themes are ignored here.

## Compositors

The plugin only talks to Noctalia, so theming works wherever Noctalia runs:
Umbriel, niri, Hyprland, Sway, Scroll, Mango, labwc and KDE Plasma. How far
the new palette reaches beyond Noctalia (window borders, terminals) depends on
Noctalia's own app templates for that compositor, as with any color scheme.

Intros and loops use mpvpaper, which needs `wlr-layer-shell` (every compositor
above has it). Players go on the layer-shell `bottom` layer, above Noctalia's
wallpaper, so hand-overs never show a gap. Two exceptions:

- If Noctalia's desktop widgets are on, loops go on the `background` layer
  (below the widgets) and Noctalia's wallpaper is switched off under them.
- On KDE Plasma, Noctalia's wallpaper itself is on the `bottom` layer, so it is
  switched off while a video plays; expect a brief blink when an intro ends.

A see-through bar can show the still instead of the moving video: compositors
often blur bars against a cached copy of the wallpaper layer, which holds the
still. To blur the live video instead, set `blur_optimized = false` for the
`noctalia-bar-*` layers on Umbriel, or `xray false` on niri (some GPU cost
while a video plays).

Developed and tested on Umbriel; reports from other compositors are welcome.

## Disk use and uninstalling

Everything the plugin downloads lives in
`~/.local/state/noctalia/plugins/data/iwasironman/omarchy-themes/`. Omarchy's
themes themselves are small (about 12 MB), but each theme's wallpapers,
intros and loops are fetched the first time it's applied or its wallpapers are
opened, and community themes ship their wallpapers in their repos: 50 to
several hundred MB each with video. Remove community themes you don't use
with the trash button on their card.

Uninstalling the plugin from Noctalia's settings deletes that folder and the
`Omarchy …` palettes it wrote, and switches Noctalia back to its default color
scheme if an Omarchy palette was active. Pick another wallpaper afterwards if
yours was one of the theme backgrounds.

## Requirements

- `git`
- `mpvpaper` for intros and loops (stills work without it). Don't run
  Noctalia's Video Wallpaper plugin at the same time; both drive mpvpaper.
- `vipsthumbnail`, `magick` or `ffmpeg` for card thumbnails (optional).

## Credits

Themes, backgrounds, intros and loops are Omarchy's and their authors'
(MIT, © David Heinemeier Hansson and contributors). The color resolver is a
port of Omarchy's `bin/omarchy-theme-color`. This plugin is not affiliated
with Omarchy or Basecamp.
