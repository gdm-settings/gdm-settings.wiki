## Run-time Dependencies

- [GDM](https://wiki.gnome.org/Projects/GDM) (obviously)
- [Polkit](https://gitlab.freedesktop.org/polkit/polkit)
- [LibAdwaita](https://gnome.pages.gitlab.gnome.org/libadwaita)
- [GLib](https://gitlab.gnome.org/GNOME/glib)
- [PyGObject](https://pygobject.readthedocs.io)
- [GetText](https://www.gnu.org/software/gettext)

**Packagers!** If packaging in a universal format (e.g. AppImage, snap, etc.), do not include _GDM_ and _Polkit_ inside the package.

## Build-time Dependencies

- [Meson](https://mesonbuild.com) (v0.58 or newer)
- [Blueprint Compiler](https://jwestman.pages.gitlab.gnome.org/blueprint-compiler) (latest) (No need to install it manually)
- [GObject Introspection](https://gi.readthedocs.io) (required for 'Blueprint Compiler' to work correctly)

**Note:** Blueprint Compiler will automatically be downloaded and configured (only) for this app

## How to install dependencies?

You need to run the following commands in terminal to install the dependencies

### On Arch/Manjaro

```bash
sudo pacman -S --needed gdm polkit libadwaita glib2-devel python-gobject gettext #Runtime Dependencies
sudo pacman -S --needed meson gobject-introspection                              #Build Dependencies
```

### On Fedora

```bash
sudo dnf install gdm polkit libadwaita-devel glib2-devel pygobject3-devel gettext #Runtime Dependencies
sudo dnf install meson gobject-introspection                                      #Build Dependencies
```

### On Debian/Ubuntu

> [!WARNING]
> Most of the time, GDM Settings depends on the latest GNOME platform and dependencies. So, you'll most probably
> need to be using Debian testing, or the latest non-LTS Ubuntu version to be able to build GDM Settings from source.

> [!TIP]
> You can use tools like [distrobox](https://distrobox.it) and [apx](https://dev-apx.vanillaos.org) to acquire a build
> environment with the latest dependencies.
> But note that running GDM Settings inside distrobox **won't work**. Once, you have built GDM Settings inside distrobox,
> you'll have to package it (e.g. into an AppImage), and run it on the host.

```bash
sudo apt install gdm3 policykit-1 libadwaita-1-dev libglib2.0-dev python-gi-dev gettext #Runtime Dependencies
sudo apt install meson gobject-introspection                                            #Build Dependencies
```