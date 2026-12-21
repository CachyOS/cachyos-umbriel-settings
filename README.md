# CachyOS Umbriel

[Umbriel](https://github.com/noctalia-dev/umbriel) with scrolling windows, Luciole, Kitty and Noctalia. Click the CachyOS logo to launch apps, or the keyboard button beside it to see the shortcuts. Move the pointer to the bottom edge to reveal the dock.

[Watch the one-minute VM demo](screenshots/workflow.mp4) · [Install](#try-it-on-cachyos) · [Shortcuts](#shortcuts) · [Configuration](#configuration)

![CachyOS wallpaper, floating top bar and dock](screenshots/desktop.png)

The wallpaper sets the palette. **Super+X** opens the control center, where the theme button cycles through Dark, Light and Auto. **Super+Shift+W** opens the wallpaper picker.

| Luciole and tabbed Kitty windows | Light mode |
| --- | --- |
| [![Luciole and btop](screenshots/luciole.png)](screenshots/luciole.png) | [![Light theme](screenshots/light.png)](screenshots/light.png) |
| **Quick terminal** | **Control center** |
| [![Scratchpad](screenshots/scratchpad.png)](screenshots/scratchpad.png) | [![Noctalia control center](screenshots/control-center.png)](screenshots/control-center.png) |
| **Noctalia Greeter** | **Screenshot editor** |
| [![Umbriel selected at login](screenshots/greeter.png)](screenshots/greeter.png) | [![Editing a screenshot in Noctalia](screenshots/annotate.png)](screenshots/annotate.png) |

Captured in CachyOS under KVM. Tested with Umbriel 1.1.0, Noctalia 5.8.0, Luciole 1.2.0 and Noctalia Greeter 1.7.3.

## Try it on CachyOS

Use the three matching directories from the bundle or checkouts with the same changes. Keep them side by side and run the commands below from `cachyos-umbriel-settings`. The two companion directories must include the updated XDG autostart entry and the Umbriel shell profile.

| Directory | Files it provides |
| --- | --- |
| [cachyos-compositor-settings](https://github.com/CachyOS/cachyos-compositor-settings) | XDG autostart, Kanshi, Kitty, Fastfetch, GTK and fallback applications |
| [cachyos-noctalia-settings](https://github.com/CachyOS/cachyos-noctalia-settings) | Noctalia profiles, greeter presets, btop theme selection and screenshot settings |
| [cachyos-umbriel-settings](etc/skel/.config/) | Compositor, keyboard shortcuts, Luciole, portal and session-specific application defaults |

Start with a fresh account. The shell profile is selected per desktop, but GUI overrides, GTK, Kitty and other application settings are shared. Back up your personal settings first. The copy below makes numbered backups of files it replaces, including any existing `mimeapps.list`. Merge any custom application associations you want to keep.

Run the installation blocks in Bash. If your login shell is Fish, start `bash` first.

```sh
sudo pacman -Syu --needed umbriel noctalia luciole kitty fastfetch btop \
  xdg-desktop-portal-umbriel xdg-desktop-portal-gtk xdg-terminal-exec \
  xdg-utils xdg-user-dirs gtk3 adw-gtk-theme gnome-keyring upower kanshi \
  cachyos-settings cachyos-wallpapers cachyos-packageinstaller \
  bibata-cursor-theme ttf-jetbrains-mono-nerd noto-fonts noto-fonts-emoji

sh -eu <<'SETUP'
common=../cachyos-compositor-settings/etc/skel/.config
shell=../cachyos-noctalia-settings/etc/skel/.config
grep -qx 'TryExec=noctalia' "$common/autostart/noctalia.desktop"
test -f "$shell/noctalia/config/umbriel/desktop.toml"
test -f etc/skel/.config/umbriel/config.toml
mkdir -p "$HOME/.config"
for src in "$common" "$shell" etc/skel/.config; do
    cp -R --backup=numbered "$src/." "$HOME/.config/"
done
SETUP
```

Select **Umbriel** at login, or run `start-umbriel` from a TTY. It starts the systemd session and processes XDG autostart. The shared entry starts Noctalia once. Remove any older manual `noctalia` startup command if you merged configs. Keep the preset in the welcome screen. GNOME Keyring may ask you to create or unlock a keyring for encrypted history.

### Noctalia Greeter

You can keep your current display manager. To switch, log out and use a separate TTY such as tty3. Check that the session list includes Umbriel. If you already use greetd, review your custom settings first. The following steps replace its configuration with numbered backups and select greetd for the next boot.

```sh
sudo pacman -S --needed noctalia-greeter
noctalia-greeter sessions

sh -eu <<'GREETER'
src=../cachyos-noctalia-settings/usr/share/noctalia-greeter
test -f "$src/config.toml"
test -f "$src/umbriel.toml"
if systemctl is-active --quiet greetd.service; then
    sudo systemctl stop greetd.service
fi
sudo systemd-tmpfiles --create noctalia-greeter.conf
sudo usermod -d /var/lib/noctalia-greeter -s /usr/bin/nologin greeter
sudo install --backup=numbered -m 644 "$src/config.toml" /etc/greetd/config.toml
sudo install --backup=numbered -o greeter -g greeter -m 644 \
    "$src/umbriel.toml" /var/lib/noctalia-greeter/greeter.toml
sudo systemctl enable --force greetd.service
GREETER
```

The Umbriel greeter preset selects the session and uses the lock screen wallpaper. For an image, install the three `etc/skel` trees before creating users and use this greeter preset in place of the generic one. Leave PAM and account policy to the distribution.

## Shortcuts

| Keys | Action |
| --- | --- |
| Super or Super+Space | Launcher |
| Super+F1 | Show all bindings |
| Super+Enter, Super+E, Super+W | Terminal, Luciole or your configured default browser |
| Super+X, Super+Z, Super+V | Control center, Noctalia settings or clipboard history |
| Super+L, Super+Esc | Lock or open the session menu |
| Super+O, Alt+Tab | Workspace overview or window switcher |
| Super+Tab | Cycle scrolling, dwindle, master and stacking on this workspace |
| Super+arrows | Focus a window. Add Shift to move it or Ctrl to send it to another monitor |
| Super+1–9 | Select a workspace on this monitor. Add Shift to move the window there |
| Super+R, Super+Shift+R | Cycle window sizes forward or backward |
| Super+Q, Super+F, Super+M | Close, toggle fullscreen or maximize |
| Super+T, Super+Shift+T, Super+P | Toggle floating, switch focus between floating and tiled windows, or pin |
| Print, Super+Print | Edit a region or the whole screen in [Noctalia](screenshots/annotate.png). Done copies the image. Save also writes it to Pictures. |

**Tabs** · In scrolling mode, press **Super+,** or **Super+.** to move a window into the left or right column. Add Ctrl to pull a neighbor into the current column. **Super+G** toggles the group between stacked windows and tabs. Switch tabs with **Super+Alt+Left/Right**. Add Shift to move the entire column.

**Scratchpad** · **Super+S** shows or hides the scratchpad and opens Kitty when it is empty. **Super+Shift+S** puts a window aside. While the scratchpad is visible, use **Super+Alt+S** to cycle through its windows and **Super+Ctrl+S** to restore the focused one.

**Workspaces** · Each monitor gets its own dynamic list. Opening a window on the last workspace creates another empty one. Number shortcuts select positions with `--index`. The keyboard layout follows the system keymap.

## Configuration

[config.toml](etc/skel/.config/umbriel/config.toml) imports eight modules, followed by the optional `noctalia.toml` that Noctalia generates on login.

| Module | What to change |
| --- | --- |
| [general](etc/skel/.config/umbriel/config/general.toml) | XWayland, Qt portals and shell profile |
| [inputs](etc/skel/.config/umbriel/config/inputs.toml) | Keyboard, touchpad and cursor |
| [layout](etc/skel/.config/umbriel/config/layout.toml) | Scrolling, gaps and window rules |
| [appearance](etc/skel/.config/umbriel/config/appearance.toml) | Borders, corners and blur |
| [animations](etc/skel/.config/umbriel/config/animations.toml) | Window motion, workspace transitions and scratchpad dimming |
| [workspaces](etc/skel/.config/umbriel/config/workspaces.toml) | Workspace behavior and scratchpad layout |
| [overview](etc/skel/.config/umbriel/config/overview.toml) | Zoom and background |
| [keybinds](etc/skel/.config/umbriel/config/keybinds.toml) | Shortcuts, media and brightness keys |

Umbriel exports `CACHYOS_NOCTALIA_PROFILE=umbriel` to the session. Edit `~/.config/noctalia/config/umbriel/` for the bar, dock, wallpaper and theme. With the variable unset, the shared Noctalia config selects Apathy. GUI changes in `~/.local/state/noctalia/settings.toml` override both presets.

The [directory handler](etc/skel/.config/umbriel-mimeapps.list) and [terminal selection](etc/skel/.config/umbriel-xdg-terminals.list) belong to Umbriel. [Portals](etc/skel/.config/xdg-desktop-portal/umbriel-portals.conf) use Umbriel for screen sharing and Luciole for Open and Save dialogs, with GTK as fallback. Apps with their own dialogs keep them. Leave [Luciole](etc/skel/.config/luciole/config.toml) colors on Auto to follow Noctalia.

### Verify the session

Run these inside Umbriel. The last three commands should print `umbriel`, `dev.noctalia.luciole.desktop` and `kitty.desktop`.

```sh
umbriel config validate
noctalia config validate
luciole config validate ~/.config/luciole/config.toml
printenv CACHYOS_NOCTALIA_PROFILE
xdg-mime query default inode/directory
xdg-terminal-exec --print-id
```

Based on [CachyOS Umbriel settings](https://github.com/CachyOS/cachyos-umbriel-settings/tree/ef951aafd23db660783d9bea0fc9cbf66989cd39) and [cachyos-compositor-template](https://github.com/s0me1newithhand7s/cachyos-compositor-template). The [CachyOS Hyprland preset](https://github.com/CachyOS/cachyos-hypr-noctalia) informed the shortcuts. [msakhraoui’s Umbriel setup](https://github.com/msakhraoui/umbriel-dotfiles) inspired the grouped bar.
