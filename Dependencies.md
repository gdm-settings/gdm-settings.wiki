## Run-time Dependencies

- [LibAdwaita](https://gnome.pages.gitlab.gnome.org/libadwaita)
- [GLib](https://gitlab.gnome.org/GNOME/glib)
- [PyGObject](https://pygobject.readthedocs.io)
- [GetText](https://www.gnu.org/software/gettext)

## Build-time Dependencies

- [Meson](https://mesonbuild.com) (v0.58 or newer)
- [Blueprint Compiler](https://jwestman.pages.gitlab.gnome.org/blueprint-compiler) (latest) (No need to install it manually)
- [GObject Introspection](https://gi.readthedocs.io) (required for 'Blueprint Compiler' to work correctly)

**Note:** Blueprint Compiler will automatically be downloaded and configured (only) for this app

## Host System Dependencies

- [GDM](https://wiki.gnome.org/Projects/GDM) (obviously)
- [Polkit](https://gitlab.freedesktop.org/polkit/polkit) (for privilege escalation)

**Normal users!** Ignore these dependencies.

**Packagers!** These dependencies should be present on the system on which the application is supposed to run. So,

- If you are packaging for a distro, add these to the dependency list of the package.
- Otherwise, ignore these.

## How to install dependencies?

You need to run the following commands in terminal to install the dependencies

### On Debian/Ubuntu

**Note:** LibAdwaita (libadwaita-1-dev) will only be available in Debian 12 and Ubuntu 22.04 or later

```bash
sudo apt install libadwaita-1-dev libglib2.0-dev python-gi-dev gettext #Runtime Dependencies
sudo apt install meson gobject-introspection #Build Dependencies
```

### On Arch/Manjaro

```bash
sudo pacman -S libadwaita glib2 python-gobject gettext #Runtime Dependencies
sudo pacman -S meson gobject-introspection #Build Dependencies
```

### On Fedora

```bash
sudo dnf install libadwaita-devel glib2-devel pygobject3-devel gettext #Runtime Dependencies
sudo dnf install meson gobject-introspection #Build Dependencies
```