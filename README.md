# dotfiles

These are the dotfiles for my Artix Linux computer, which runs KDE Plasma on Wayland.
I manage them with [chezmoi](https://www.chezmoi.io/), so one command sets up a new machine.

## Apps

| App                                    | Purpose              | Configuration                  |
| -------------------------------------- | -------------------- | ------------------------------ |
| [Emacs](https://www.gnu.org/s/emacs/)  | Main editor          | [`dot_emacs.d`](dot_emacs.d)   |
| [Foot](https://codeberg.org/dnkl/foot) | Terminal             | [`foot.ini`](dot_config/foot)  |
| [Tmux](https://github.com/tmux/tmux)   | Terminal multiplexer | [`tmux.conf`](dot_config/tmux) |
| [Vis](https://github.com/martanne/vis) | Small Vi-like editor | Defaults                       |
| Bash                                   | Shell                | [`dot_bashrc`](dot_bashrc)     |

- **Emacs:** Magit for Git, Vertico and Corfu for completion, and Tree-sitter for syntax highlighting.
- **Tmux:** Sessions are saved every five minutes and restored after a restart.
- **Theme:** Emacs, Foot, and Tmux share the Modus Vivendi Tinted palette, which is documented in [THEME.md](THEME.md).
- **Fonts:** [Fira Code](https://github.com/tonsky/FiraCode) for text, and [JetBrains Mono](https://github.com/JetBrains/JetBrainsMono) for italics.

## Setup

Install the apps and fonts:

```shell
sudo pacman -S --needed git gcc ripgrep emacs-wayland foot tmux vis \
    ttf-fira-code ttf-jetbrains-mono
```

Install chezmoi by following the [official instructions](https://www.chezmoi.io/install/), and then apply the dotfiles:

```shell
chezmoi init --apply Euvaz
```

Emacs downloads its packages the first time it starts.
To add a Tree-sitter grammar, run `M-x treesit-install-language-grammar` and choose a language.

## Updating

Preview the incoming changes, and then apply them:

```shell
chezmoi git pull
chezmoi diff
chezmoi apply
```

## License

This project is licensed under the [GNU General Public License v3.0](LICENSE).
