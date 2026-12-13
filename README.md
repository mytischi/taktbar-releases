# Taktbar

Project time tracker in your system tray: project toggles, time split across parallel projects,
idle subtraction, Awake mode for calls and renders, and weekly percentages ready for your timesheet.

This repository hosts installers and updates. The source code is currently private.

| System | Download |
| --- | --- |
| Windows 10/11 | [Taktbar-Windows-setup.exe](https://github.com/mytischi/taktbar-releases/releases/latest/download/Taktbar-Windows-setup.exe) |
| macOS 11+ (Apple Silicon & Intel) | [Taktbar-macOS.dmg](https://github.com/mytischi/taktbar-releases/releases/latest/download/Taktbar-macOS.dmg) |
| Fedora, openSUSE | [x86_64 (.rpm)](https://github.com/mytischi/taktbar-releases/releases/latest/download/Taktbar-Linux.rpm) · [ARM64 (.rpm)](https://github.com/mytischi/taktbar-releases/releases/latest/download/Taktbar-Linux-arm64.rpm) |
| Ubuntu, Debian, Mint | [x86_64 (.deb)](https://github.com/mytischi/taktbar-releases/releases/latest/download/Taktbar-Linux.deb) · [ARM64 (.deb)](https://github.com/mytischi/taktbar-releases/releases/latest/download/Taktbar-Linux-arm64.deb) |
| Omarchy, Arch, any other Linux | [x86_64 (.AppImage)](https://github.com/mytischi/taktbar-releases/releases/latest/download/Taktbar-Linux.AppImage) · [ARM64 (.AppImage)](https://github.com/mytischi/taktbar-releases/releases/latest/download/Taktbar-Linux-arm64.AppImage) |

## Windows

1. Download and run the installer. Administrator privileges are not required — Taktbar installs for the current user.
2. If Windows shows “Windows protected your PC”, click **More info** → **Run anyway**.
   The installer is not yet signed with a publisher certificate, so SmartScreen does not recognize it.
3. The Taktbar icon appears under the `^` arrow on the right side of the taskbar. Drag it onto the taskbar so you can always see when tracking is active.

## macOS

1. Open `Taktbar-macOS.dmg` and drag Taktbar into **Applications**.
2. First launch: macOS will say it cannot verify the developer (Taktbar does not have an Apple Developer certificate yet).
   Close the dialog, open **System Settings → Privacy & Security**, and click **Open Anyway** at the bottom. Or run one command in Terminal:
   `xattr -dr com.apple.quarantine /Applications/Taktbar.app`
3. Taktbar lives in the top-right menu bar and does not appear in the Dock.

## Fedora

```sh
sudo dnf install ./Taktbar-Linux.rpm
# or on ARM64:
sudo dnf install ./Taktbar-Linux-arm64.rpm
```

GNOME (default Fedora Workstation) does not show tray icons without an extension. Install it once and log out and back in:

```sh
sudo dnf install gnome-shell-extension-appindicator
gnome-extensions enable appindicatorsupport@rgcjonas.gmail.com
```

Taktbar still works without the extension: open it from the application launcher to show the window.

## Omarchy (Hyprland) and Arch

Use `Taktbar-Linux.AppImage` on x86_64 or `Taktbar-Linux-arm64.AppImage` on ARM64 (e.g. Apple Silicon):

```sh
mkdir -p ~/Applications
mv ~/Downloads/Taktbar-Linux*.AppImage ~/Applications/
chmod +x ~/Applications/Taktbar-Linux*.AppImage
~/Applications/Taktbar-Linux*.AppImage
```

On first launch, Taktbar adds itself to the application menu (`Super+Space`) and autostart.
Its icon appears in the Waybar tray. If the AppImage fails to launch with a FUSE error: `sudo pacman -S fuse2`.

## Ubuntu, Debian

```sh
sudo apt install ./Taktbar-Linux.deb
# or on ARM64:
sudo apt install ./Taktbar-Linux-arm64.deb
```

## Updates

Taktbar checks for updates on startup and every 6 hours. When a new version is available,
a green dot appears on the settings icon: **Settings → Updates → Update and restart**.
Your tracked time is preserved. On Linux, `.rpm` and `.deb` updates prompt for your password
since packages install system-wide; AppImage updates without a password.

All versions and release notes: [Releases](https://github.com/mytischi/taktbar-releases/releases).
