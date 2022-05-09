This page provides instructions on how to install [Login Manager Settings](https://github.com/realmazharhussain/gdm-settings).

## Flatpak
<a href='https://flathub.org/apps/details/io.github.realmazharhussain.GdmSettings'><img width='160' alt='Download on Flathub' src='https://flathub.org/assets/badges/flathub-badge-en.png'/></a>

This application is available on [FlatHub](https://flathub.org). Just search for 'gdm settings' or 'login manager settings' in your software store and install it if FlatHub is correctly configured on your computer. If not, click [here](https://flatpak.org/setup) for instructions on how to setup Flatpak and FlatHub on your computer.

**Note:** All flatpak applications need [xdg-desktop-portal](https://github.com/flatpak/xdg-desktop-portal) package and an `xdg-desktop-portal` implementation ([xdg-desktop-portal-gnome](https://gitlab.gnome.org/GNOME/xdg-desktop-portal-gnome) for GNOME, [xdg-desktop-portal-kde](https://github.com/KDE/xdg-desktop-portal-kde) for KDE and other Qt/KDE based DEs, [xdg-desktop-portal-lxqt](https://github.com/lxqt/xdg-desktop-portal-lxqt) for LXQt, [xdg-desktop-portal-gtk](https://github.com/flatpak/xdg-desktop-portal-gtk) for GTK-based DEs like cinnamon and xfce, [xdg-desktop-portal-wlr](https://github.com/emersion/xdg-desktop-portal-wlr) for [wlroots](https://gitlab.freedesktop.org/wlroots/wlroots)-based DEs/WMs like [sway](https://github.com/swaywm/sway), etc.) to work properly.

**Also Note:** If available, it is recommended that you install distro-specific version of the app instead of this Flatpak.

## On Arch/Manjaro

This app is available in the AUR as [gdm-settings](https://aur.archlinux.org/packages/gdm-settings) and [gdm-settings-git](https://aur.archlinux.org/packages/gdm-settings-git) (recommended). You can install it using your favorite AUR helper. For example,

````bash
yay -S gdm-settings-git
````

or

```bash
paru -S gdm-settings-git
```

or

```bash
pamac install gdm-settings-git
```

**Note:**  I recommend installing `gdm-settings-git` instead of regular `gdm-settings` package because in this stage of development, `gdm-settings-git`, having new fixes included, may have fewer issues (relatively).

## Manual Installation

First of all, make sure all build-time and run-time [dependencies](https://github.com/realmazharhussain/gdm-settings/wiki/Dependencies) are installed

### Method 1

1. Download and extract this [zip file](https://github.com/realmazharhussain/gdm-settings/archive/refs/heads/main.zip) (or this [tar.gz file](https://github.com/realmazharhussain/gdm-settings/archive/refs/heads/main.tar.gz))
1. Go to the folder where you extracted that file
1. Open your terminal application in that folder
1. Type `meson build` and press Enter
1. Type `meson install -C build` and press Enter
1. Type your password and press Enter

### Method 2

First, make sure git is installed on your system then run the following commands in the terminal

```bash
git clone --depth=1 https://github.com/realmazharhussain/gdm-settings
cd gdm-settings
meson build
meson install -C build
```