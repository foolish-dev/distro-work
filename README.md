<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/header.svg"/>
    <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg"/>
    <img src="assets/header.svg" alt="distro-work header banner" width="900"/>
  </picture>
</p>

# distro-work

Archived Arch Linux + niri dotfiles.

![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=flat-square)

> [!IMPORTANT]
> This repository is archived and read-only. It holds an earlier version of the owner's niri dotfiles. They were superseded by [foolish-dev/thanatos-linux](https://github.com/foolish-dev/thanatos-linux). Use that repository for anything current.

This was a personal desktop setup for Arch Linux. It used the [niri](https://github.com/YaLTeR/niri) scrollable-tiling Wayland compositor, the [Noctalia](https://github.com/noctalia-dev/noctalia-shell) shell, kitty, tmux, zsh and Neovim, plus a large set of offensive-security tools from [BlackArch](https://blackarch.org). Two install scripts set up packages and symlinked the configs into `$HOME`.

> [!WARNING]
> Do not run `bootstrap.sh` from this repository. It clones `foolish-dev/niri-dotfiles`. That repository was renamed to `thanatos-linux`, so GitHub now redirects the clone to the newer project rather than this snapshot.

<img src="assets/divider.svg" alt="" width="900"/>

## Contents

- **Compositor and shell**: `.config/niri/config.kdl` and `.config/noctalia/` (`settings.json`, `plugins.json`). Noctalia is started from niri with `spawn-at-startup "qs" "-c" "noctalia-shell"`.
- **Terminal stack**: kitty, tmux (`Ctrl-a` prefix), zsh (`.zshrc`), Starship, fuzzel, lazygit, fastfetch and neofetch.
- **Neovim**: a lazy.nvim config under `.config/nvim/`. Mason installs 16 LSP servers: `lua_ls`, `pyright`, `ruff`, `clangd`, `rust_analyzer`, `gopls`, `zls`, `ts_ls`, `html`, `cssls`, `jsonls`, `tailwindcss`, `bashls`, `yamlls`, `dockerls` and `terraformls`.
- **Theming**: GTK 3/4 and qt5ct/qt6ct settings, plus pywal templates for kitty, tmux and Noctalia in `.config/wal/templates/`. Noctalia's wallpaper hook ran [grogu](https://github.com/foolish-dev/grogu), which repainted the desktop from the current wallpaper.
- **AI tooling**: an OpenCode config (`.config/opencode/`) with Ollama, LM Studio, Anthropic and Google providers, 10 MCP servers and an agent pack from the [heimdall_opencode](https://github.com/SuperClaude-Org/heimdall_opencode) git submodule. There is also a config for the owner's Telia agent (`.config/telia/config.toml`) with the same 10 MCP servers.
- **User services** (`.config/systemd/user/`): `awww`, `cliphist`, `hexstrike-server` (the [HexStrike AI](https://github.com/0x4m4/hexstrike-ai) backend), `llama-crow9b` (a llama.cpp server on `127.0.0.1:18081`) and a monthly `fwupd-check` timer that only reports updates.
- **Scripts** in `.local/bin/`: `cheat`, `colorbars`, `colorblocks`, `dev`, `dotfiles-check`, `fwupd-check`, `gclone`, `hexstrike-mcp`, `mkproj`, `pipes`, `proj`, `sddm-theme` and `wallpaper`.
- **Launcher entries**: 147 `.desktop` files in `.local/share/applications/` that open terminal security tools in kitty.
- **SDDM**: `etc/sddm.conf.d/niri.conf` (theme `noctalia`), two Tokyo Night variants of the astronaut theme, and a path unit that syncs the login background with the Noctalia wallpaper.
- **Wallpapers**: 23 images in `wallpapers/`.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/stack.svg"/>
  <source media="(prefers-color-scheme: light)" srcset="assets/stack-light.svg"/>
  <img src="assets/stack.svg" alt="Stack overview diagram" width="900"/>
</picture>

<img src="assets/divider.svg" alt="" width="900"/>

## Screenshots

<p align="center">
  <img src="screenshots/desktop.png" alt="niri + Noctalia desktop" width="900"/>
</p>

| | |
|---|---|
| <img src="screenshots/noctalia-launcher.png" alt="Noctalia launcher" width="440"/> | <img src="screenshots/nvim.png" alt="Neovim" width="440"/> |
| <img src="screenshots/noctalia-control.png" alt="Noctalia control center" width="440"/> | <img src="screenshots/terminal.png" alt="Terminal" width="440"/> |

`screenshots/capture.sh` recaptured these with `grim`.

<img src="assets/divider.svg" alt="" width="900"/>

## How it was installed

The scripts are kept for reference. They expect the checkout at `~/niri-dotfiles` (`bootstrap.sh`, `dotfiles-check` and `sddm-theme` default to that path).

`install.sh` (Arch only):

1. Initialises the `heimdall_opencode` submodule if it is empty.
2. Installs `yay` if neither `yay` nor `paru` is present.
3. Adds the BlackArch repository (via `strap.sh`) and the Chaotic AUR repository.
4. Installs 362 packages in six groups: core (47), shell (18), fonts (10), development (34), security (66) and BlackArch (187).
5. Sets zsh as the login shell. Configures NetworkManager to use iwd. Enables NetworkManager, iwd, bluetooth, docker, sddm and power-profiles-daemon. Adds the user to the `docker` and `wireshark` groups.
6. Installs Zinit, clones HexStrike AI into `~/tools/hexstrike-ai` with a Python venv, and runs `cargo install` for Telia and grogu.

`deploy.sh`:

1. Symlinks 17 `.config/` directories, `.zshrc`, `.gitignore_global`, `.editorconfig`, `starship.toml`, the scripts, the desktop entries and the wallpapers. Anything it replaces is moved to `~/.dotfiles-backup/<timestamp>/`.
2. Links the tracked `.gitconfig` to `~/.config/git/dotfiles.config`. It then writes an untracked `~/.gitconfig` stub that includes it, plus `~/.gitconfig.local` for the user's identity (`GIT_USER_NAME` / `GIT_USER_EMAIL`, or a prompt).
3. Enables `hexstrike-server.service`.
4. Uses `sudo` to install the SDDM config and the wallpaper-sync units. Set `DOTFILES_SKIP_SDDM_SYNC=1` to skip the sync units. If `sddm-astronaut-theme` is installed, it also creates an upgrade-proof copy of that theme.

`installer/` is a Rust port of both scripts. It builds two binaries, `niri-install` and `niri-deploy`.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/keybinds.svg"/>
  <source media="(prefers-color-scheme: light)" srcset="assets/keybinds-light.svg"/>
  <img src="assets/keybinds.svg" alt="Keybinds card" width="900"/>
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/neovim.svg"/>
  <source media="(prefers-color-scheme: light)" srcset="assets/neovim-light.svg"/>
  <img src="assets/neovim.svg" alt="Neovim card" width="900"/>
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/launcher.svg"/>
  <source media="(prefers-color-scheme: light)" srcset="assets/launcher-light.svg"/>
  <img src="assets/launcher.svg" alt="Launcher card" width="900"/>
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/blackarch.svg"/>
  <source media="(prefers-color-scheme: light)" srcset="assets/blackarch-light.svg"/>
  <img src="assets/blackarch.svg" alt="BlackArch card" width="900"/>
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/terminal.svg"/>
  <source media="(prefers-color-scheme: light)" srcset="assets/terminal-light.svg"/>
  <img src="assets/terminal.svg" alt="Terminal card" width="900"/>
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/palette.svg"/>
  <source media="(prefers-color-scheme: light)" srcset="assets/palette-light.svg"/>
  <img src="assets/palette.svg" alt="Tokyo Night palette" width="900"/>
</picture>

<img src="assets/divider.svg" alt="" width="900"/>

## Layout

```text
.config/            niri, noctalia, kitty, tmux, nvim, opencode, telia, wal, systemd/user, ...
.local/bin/         helper scripts
.local/share/applications/   147 launcher entries
etc/                SDDM config, astronaut theme variants, wallpaper-sync units
installer/          Rust port of install.sh + deploy.sh
wallpapers/         23 wallpapers
screenshots/        README screenshots + capture.sh
assets/             README SVG cards
bootstrap.sh        curl | bash entry point (clones the renamed repo; do not use)
install.sh          package + repository setup
deploy.sh           symlink deployer
```

## Development

CI (`.github/workflows/lint.yml`) ran four jobs on `main`:

```bash
shellcheck --severity=warning install.sh deploy.sh bootstrap.sh .local/bin/*   # shell scripts only
npx markdownlint-cli2 "**/*.md"
xmllint --noout assets/*.svg
cd installer && cargo build --release --locked && cargo clippy --release --locked --all-targets -- -D warnings
```

## License

MIT. See [LICENSE](LICENSE). The `heimdall_opencode` submodule is upstream code under its own license.
