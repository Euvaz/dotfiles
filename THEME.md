# Theme: modus-vivendi-tinted

Applied across this personal config.

Upstream: https://github.com/protesilaos/modus-themes
Docs: https://protesilaos.com/emacs/modus-themes

## Verification

The following hex values were **not** transcribed from the docs page,
as the page is not reliable for the exact hex values.

They were instead derived directly from the theme's implementation in
Emacs by loading `modus-vivendi-tinted` and querying its resolved
palette:

```elisp
(require 'modus-themes)
(modus-themes-get-color-value 'fg-term-red t 'modus-vivendi-tinted)
```

This step can be repeated if the palette ever needs re-deriving.
Do not reference the values from the website.

## Palette

| ANSI slot        | modus-themes name                          | Hex       | Used by                                              |
|------------------|--------------------------------------------|-----------|------------------------------------------------------|
| background       | `bg-main`                                  | `#0d0e1c` | Foot, Emacs                                          |
| foreground       | `fg-main`                                  | `#ffffff` | Foot, Emacs                                          |
| black            | `fg-term-black`                            | `#000000` | Foot                                                 |
| red              | `fg-term-red`, `red`                       | `#ff5f59` | Foot                                                 |
| green            | `fg-term-green`, `green`                   | `#44bc44` | Foot                                                 |
| yellow           | `fg-term-yellow`, `yellow`                 | `#d0bc00` | Foot, Tmux (message)                                 |
| blue             | `fg-term-blue`, `blue`                     | `#2fafff` | Foot, Tmux (active window/border), Bash (PS1 slot 4) |
| magenta          | `fg-term-magenta`, `magenta`               | `#feacd0` | Foot                                                 |
| cyan             | `fg-term-cyan`, `cyan`                     | `#00d3d0` | Foot                                                 |
| white            | `fg-term-white`                            | `#a6a6a6` | Foot                                                 |
| black (bright)   | `fg-term-black-bright`                     | `#595959` | Foot                                                 |
| red (bright)     | `fg-term-red-bright`, `red-warmer`         | `#ff6b55` | Foot                                                 |
| green (bright)   | `fg-term-green-bright`, `green-cooler`     | `#11c777` | Foot                                                 |
| yellow (bright)  | `fg-term-yellow-bright`, `yellow-warmer`   | `#fec43f` | Foot                                                 |
| blue (bright)    | `fg-term-blue-bright`, `blue-warmer`       | `#79a8ff` | Foot                                                 |
| magenta (bright) | `fg-term-magenta-bright`, `magenta-cooler` | `#b6a0ff` | Foot, Bash (PS1 slot 13)                             |
| cyan (bright)    | `fg-term-cyan-bright`, `cyan-cooler`       | `#6ae4b9` | Foot, Bash (PS1 slot 14)                             |
| white (bright)   | `fg-term-white-bright`                     | `#ffffff` | Foot                                                 |
| `border`         | `border`                                   | `#61647a` | Tmux (pane border)                                   |
| `bg-inactive`    | `bg-inactive`                              | `#2b3045` | Tmux (status bar)                                    |

## Application

- **`dot_bashrc`** - `PS1` uses 256-color slot indices instead of hex,
  so it inherits whatever ANSI palette the terminal defines.
- **`dot_config/foot/foot.ini`** - Maps the palette above directly to
  `regular0-7`/`bright0-7`.
- **`dot_config/tmux/tmux.conf`** - Status bar, pane border, and
  message styling, using the exact hex values.
- **`dot_emacs.d/ui.el`** - Loads `modus-vivendi-tinted` via
  `load-theme`, tracking upstream automatically.
