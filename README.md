# Dotfiles - CachyOS + Niri + Noctalia

## Sistem
- Distro: CachyOS Linux
- Kernel: linux-cachyos
- Compositor: Niri (tiling Wayland)
- Shell: Noctalia (Quickshell-based)
- Terminal: Alacritty
- Launcher: Fuzzel
- File Manager: Thunar
- Shell CLI: Fish

## Aplikasi Terinstall

### Gaming
- steam
- heroic-games-launcher-bin
- faugus-launcher
- protonplus
- gamemode
- gamescope
- winetricks
- mangohud

### Emulator
- rpcs3-bin (AUR) - PS3
- PCSX2 (Flatpak: net.pcsx2.PCSX2) - PS2

### Browser/Media/Communication
- firefox
- vesktop
- vlc + vlc-plugins-all
- mpv
- yt-dlp
- qview (image viewer)

### File Management
- thunar + thunar-archive-plugin
- xarchiver
- 7zip, unrar, unzip, zip
- qbittorrent

### System Tools
- corectrl (GPU control, butuh polkit rule)
- cpupower
- btop
- smartmontools
- pavucontrol
- scrcpy

### Wayland/X11 Compatibility
- xorg-xwayland
- xwayland-satellite (wajib untuk Steam/app X11 di Niri)

### Theming
- papirus-icon-theme
- xcursor-themes
- qt6ct

### Lock Screen / Session
- swaylock
- greetd + greetd-tuigreet (auto-boot ke niri-session)

### AUR Helper
- yay-bin

### Clipboard
- cliphist
- wl-clipboard

## Setup requirements
- niri, noctalia-shell, alacritty, fuzzel, thunar, fish
- xwayland-satellite (WAJIB untuk Steam/app X11 lewat XWayland)
- gamemode, gamescope untuk gaming
- flatpak untuk PCSX2

## Manual steps (tidak di-symlink otomatis)
- system/90-corectrl.rules → copy ke /etc/polkit-1/rules.d/
- fstab: sesuaikan UUID drive dengan `lsblk -f` (JANGAN pakai opsi windows_names untuk NTFS!)
- greetd config.toml untuk auto-boot ke niri-session
- Restore Flatpak: `flatpak install flathub net.pcsx2.PCSX2`

## Path yang di-hardcode (sesuaikan setelah restore)
- Noctalia settings.json:
  - Wallpaper directory: /home/albert/Pictures/Wallpapers
  - Avatar image: /mnt/hdd/Wallpaper/1405987.png

## Known issues
- NTFS mount JANGAN pakai opsi `windows_names` (break Proton symlink)
- RX 6500 XT: rawan GPU SW CTF thermal shutdown, atur power limit di CoreCtrl
- Cursor invisible di beberapa game Wine/Proton: set PROTON_USE_SOFTWARE_CURSOR=1
- Game RPG Maker MV/MZ (NW.js based): kalau cursor tidak muncul, edit package.json
  tambahkan chromium-args: --disable-gpu-compositing --use-gl=swiftshader
- semua masalah game tentang cursor hilang/tidak masuk di jendela game bisa
  diatasi dengan=PROTON_ENABLE_WAYLAND=1 yang dibawah saya sudah yakin berhasil
  jadi lupakan issue cursor diatas

## Cara restore paket
```bash
# Install semua paket pacman/AUR
yay -S --needed - < installed-packages.txt

# Install Flatpak
flatpak install flathub net.pcsx2.PCSX2
```
