## AppImage
This app can be downloaded as an AppImage from [here](https://github.com/realmazharhussain/gdm-settings/releases/latest/download/Login_Manager_Settings.AppImage) and integrated into your system using either [appimaged](https://github.com/probonopd/go-appimage/blob/master/src/appimaged/README.md) or [AppImageLauncher](https://github.com/TheAssassin/AppImageLauncher).

**Note:** AppImage may not work properly (or at all) if sandboxed.

## Flatpak
<a href='https://flathub.org/apps/details/io.github.realmazharhussain.GdmSettings'><img width='160' alt='Download on Flathub' src='https://flathub.org/assets/badges/flathub-badge-en.png'/></a>

1. Make sure Flatpak and Flathub are set up on your computer. If not, click [here](https://flatpak.org/setup) for instructions on how to do so.
1. Make sure [xdg-desktop-portal](https://github.com/flatpak/xdg-desktop-portal) package is installed on your computer along with at least one implementation for it.

   For example,

   - [xdg-desktop-portal-gnome](https://gitlab.gnome.org/GNOME/xdg-desktop-portal-gnome) for GNOME
   - [xdg-desktop-portal-gtk](https://github.com/flatpak/xdg-desktop-portal-gtk) for GTK-based DEs like GNOME, Cinnamon and XFCE
   - [xdg-desktop-portal-kde](https://github.com/KDE/xdg-desktop-portal-kde) for KDE and other Qt/KDE based DEs
   - [xdg-desktop-portal-wlr](https://github.com/emersion/xdg-desktop-portal-wlr) for [wlroots](https://gitlab.freedesktop.org/wlroots/wlroots)-based DEs/WMs like [sway](https://github.com/swaywm/sway)
   - [xdg-desktop-portal-lxqt](https://github.com/lxqt/xdg-desktop-portal-lxqt) for LXQt
1. Run the following command in the terminal to install it

   ```bash
   flatpak install io.github.realmazharhussain.GdmSettings
   ```

**Note:** Some features available in the AppImage and distro-specific packages are not available in the Flatpak because of the sandbox.

## ArchLinux/Manjaro

This app is available in the AUR as [gdm-settings](https://aur.archlinux.org/packages/gdm-settings), [gdm-settings-beta](https://aur.archlinux.org/packages/gdm-settings-beta) and [gdm-settings-git](https://aur.archlinux.org/packages/gdm-settings-git). You can install it using your favorite AUR helper. For example,

````bash
yay -S gdm-settings
````

or

```bash
paru -S gdm-settings
```

or

```bash
pamac install gdm-settings
```

## Gentoo Linux

**Note**: This Gentoo package is *unofficial* and provided by a *3rd party*.

This app is available in [loatchi-overlay](https://github.com/Loatchi/loatchi-overlay).

To add the overlay run

```bash
eselect repository add loatchi git https://github.com/Loatchi/loatchi-overlay.git
emaint sync -r loatchi
```
To install the app run

```bash
emerge gdm-settings
```

## Manual Installation

First of all, make sure all build-time and run-time [dependencies](https://github.com/realmazharhussain/gdm-settings/wiki/Dependencies) are installed

### Method 1

1. Download and extract this [zip file](https://github.com/realmazharhussain/gdm-settings/archive/refs/heads/main.zip) (or this [tar.gz file](https://github.com/realmazharhussain/gdm-settings/archive/refs/heads/main.tar.gz))
1. Go to the folder where you extracted that file
1. Open your terminal application in that folder
1. Type `meson build` and press Enter
1. Type `meson compile -C build` and press Enter
1. Type `meson install -C build` and press Enter
1. Type your password and press Enter

### Method 2

First, make sure git is installed on your system then run the following commands in the terminal

```bash
git clone --depth=1 https://github.com/realmazharhussain/gdm-settings
cd gdm-settings
meson build
meson compile -C build
meson install -C build
```
