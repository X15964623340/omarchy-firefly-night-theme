# Firefly Night — an Omarchy theme

A 16-bit pixel-art summer night: a dark grove, a pond, and a few drifting
fireflies. The palette stays nearly black-green so the warm yellow-green glow
does the talking, with chunky flat panels and 2px borders to keep the pixel
feel.

![Firefly Night on Omarchy](assets/firefly-night.webp)

## Palette

| Role | Color | Notes |
| --- | --- | --- |
| Background | `#0a120c` | deep forest, not pure black |
| Darker / lighter | `#040904` / `#1a2618` | panel depth |
| Foreground | `#e9f2d9` | moonlight cream |
| Accent | `#c6f05c` | firefly glow |
| Warm highlight | `#ffe066` | second light in the border gradient |
| Moss | `#9fd85a` | supports, links, secondary |
| Active border | `#9fd85a → #c6f05c → #ffe066` | moss into glow into warm yellow |

## Install

```bash
omarchy theme install https://github.com/X15964623340/omarchy-firefly-night-theme
omarchy theme set "Firefly Night"
```

Or copy the directory into place and select it from the Omarchy menu
(`Super + Space` → Style → Theme):

```bash
cp -r omarchy-firefly-night-theme ~/.config/omarchy/themes/firefly-night
omarchy theme set "Firefly Night"
```

## What it ships

- `colors.toml` — the palette everything else is generated from. Omarchy renders
  Alacritty, foot, Ghostty, Kitty, btop, Chromium, Neovim, Helix, Obsidian,
  fcitx5 and the Hyprland border from it, so the terminal, editor, system
  monitor and window borders all stay in step.
- `shell.toml` — the Omarchy bar, popups, notifications and tooltips: flat
  opaque surfaces with 2px borders, a slightly taller bar.
- `icons.theme` — `Yaru-olive-dark` icons to match the moss/yellow palette.
- `preview.png` — a real session with btop and Neovim.
- `backgrounds/` — three 16-bit pixel wallpapers:
  - `0-pine-grove.png` — fireflies through a pine grove
  - `1-pond.png` — fireflies over a summer pond
  - `2-meadow.png` — a dark meadow with a lone tree

Cycle backgrounds with `omarchy theme bg next`.

## Notes

The wallpapers are pixel-art pieces generated for this theme; they are not
photographs and are released under the same license as the rest of the theme.

## License

MIT — see [LICENSE](LICENSE).
