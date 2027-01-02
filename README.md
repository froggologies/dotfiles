# Dotfiles

Personal dotfiles managed via [chezmoi](https://www.chezmoi.io/) for macOS.

## Components

- **Shell:** Zsh managed with [antidote](https://getantidote.github.io/), prompt via [oh-my-posh](https://ohmyposh.dev/) (`froggologies` theme).
- **Terminal:** [Ghostty](https://ghostty.org/).
- **Status Bar:** [Sketchybar](https://github.com/FelixKratz/Sketchybar) with custom C helper, items for weather, prayer times, finance, system stats, media, and calendar.
- **Window Borders:** [JankyBorders](https://github.com/FelixKratz/JankyBorders).
- **Package Management:** Homebrew (machine-specific `src/<hostname>.Brewfile` or `src/Brewfile`).
- **Tool Versioning:** [mise](https://mise.jdx.dev/).
- **System Monitoring:** [btop](https://github.com/aristocratos/btop) with Catppuccin Mocha theme.
- **AI / Editors:** OpenCode, Kiro CLI configs.

## Installation

### 1. Initialize & Apply

```sh
chezmoi init https://github.com/froggologies/dotfiles.git
chezmoi apply
```

### 2. Post-apply Hooks

`chezmoi apply` runs automated hooks:

- `run_onchange_after_1_homebrew.sh.tmpl`: Runs `brew bundle` based on hostname Brewfile.
- `run_onchange_after_2_mise.sh.tmpl`: Runs `mise install` and `mise prune -y`.

## Maintenance

Update dotfiles:

```sh
chezmoi update
```

Edit config and apply:

```sh
chezmoi edit ~/.zshrc
chezmoi diff
chezmoi apply
```

## padctl

```sh
curl -fsSL \
  https://raw.githubusercontent.com/froggologies/padctl/feat/steamos-release-installer/scripts/steamos-setup.sh \
  | bash -s -- --mapping vader5
```

Uninstall:

```sh
sudo /var/usrlocal/bin/padctl uninstall \
  --immutable \
  --prefix /var/usrlocal \
  --mapping vader5
```
