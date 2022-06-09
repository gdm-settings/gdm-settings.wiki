## Flatpak
Either use the Graphical App/Software Store to uninstall or run the following command in the terminal

```bash
flatpak uninstall io.github.realmazharhussain.GdmSettings
```

## ArchLinux/Manjaro
Run the command

```bash
sudo pacman -Rs gdm-settings
```
or
```bash
sudo pacman -Rs gdm-settings-git
```
depending on if you installed `gdm-settings` package or `gdm-settigns-git` package.

## Manually Installed
1. Open the folder that you extracted/cloned during installation in the terminal
2. Run the command
   ```bash
   sudo ninja -C build uninstall
   ```
