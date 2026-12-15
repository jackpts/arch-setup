# My customized 󰣇 setup

## How to start

1. Install Arch Linux / Archcraft via `archinstall` (a minimal base is enough; GNOME is optional)
2. Run this arch-setup script after:

```sh
    pacman-key --init
    sudo pacman -Sy git
    cd $HOME/Downloads
    git clone --depth 1 https://github.com/jackpts/arch-setup.git
    sh ./arch-setup/setup.sh
```

## What it sets up

- **Sway / quickshell** desktop (the old Hyprland packages were removed from the lists).
  The `sway.desktop` / `sway-nvidia.desktop` sessions come from the `main` branch of
  [dotfiles](https://github.com/jackpts/dotfiles), which is what `setup.sh` clones.
  The bar is `jackbar` (`quickshell-git`); Hyprshot UI is no longer installed.
- **Packages:** active packages live in `pacman.txt` / `paru.txt`; optional ones are
  kept as `#` comments. `pkg_install.sh <pacman|paru>` installs them with `--needed`.
  GNOME extras (extensions dump, plasma themes) are optional/commented out.
- **Fish:** default shell is Fish, prompt is TIDE (installed with `fisher@v6`);
  Starship is configured for bash/zsh only. Keep `~/.config/fish/fish_variables` a
  regular file — symlinking it breaks TIDE's async prompt (see dotfiles README).
  `private.fish` holds gitignored secrets and must be filled in manually.
- Reboot and pick the **Sway** (or **Sway (NVIDIA)**) session in SDDM.

## VBox installation with auto disk partitioning (boot + root as ext4)

1. Load arch ISO
2. Ensure you have Inet connection
3. Then run:

```bash
    sudo pacman -Sy git
    git clone https://github.com/jackpts/arch-setup.git
    cd arch-setup
    sh ./vbox_arch_install.sh

```
