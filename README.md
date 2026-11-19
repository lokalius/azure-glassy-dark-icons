# Azure Glassy Dark Icons

This repository serves as a *complement* to the `Azure Glassy Dark Icons` repository by the author [L4ki](https://github.com/L4ki).

## Azure Glassy Dark Icons

- `KDE store`: [https://store.kde.org/p/2154036/](https://store.kde.org/p/2154036)
- `Github`: [https://github.com/L4ki/Azure-Plasma-Themes/](https://github.com/L4ki/Azure-Plasma-Themes)

## KDE

```shell
mv <Azure-Glassy-Dark-Icons>/places/64/user-trash.svg <Azure-Glassy-Dark-Icons>/places/64/backup-user-trash.svg
mv <Azure-Glassy-Dark-Icons>/places/64/user-trash-full.svg <Azure-Glassy-Dark-Icons>/places/64/backup-user-trash-full.svg
ln -s <Azure-Glassy-Dark-Icons>/places/24/user-trash.svg <Azure-Glassy-Dark-Icons>/places/64/user-trash.svg
ln -s <Azure-Glassy-Dark-Icons>/places/24/user-trash-full.svg <Azure-Glassy-Dark-Icons>/places/64/user-trash-full.svg
```

### remove symbolic

1. `actions`: `notification-....svg`, `notifications-....svg`
2. `devices`: `input-keyboard-symbolic.svg`
3. 

## Gnome

```shell
ln -s ./systemsettings.svg ./org.gnome.Settings.svg
ln -s ./thunar-filemanager.svg ./org.gnome.Nautilus.svg
ln -s ./xterm.svg ./org.gnome.Terminal.svg
ln -s ./yast-sysconfig.svg ./org.gnome.tweaks.svg
ln -s ./utilities-system-monitor.svg ./org.gnome.SystemMonitor.svg
ln -s ./extensions.svg ./org.gnome.Shell.Extensions.svg
ln -s ./mail-client.svg ./evolution.svg
ln -s ./file-roller.svg ./org.gnome.FileRoller.svg
ln -s ./gedit.svg ./org.gnome.TextEditor.svg
ln -s ./font.svg ./org.gnome.font-viewer.svg
ln -s ./accessories-character-map.svg ./org.gnome.Characters.svg
ln -s ./protoncalendar.svg ./org.gnome.Calendar.svg
ln -s ./acroread.svg ./org.gnome.Evince.svg
ln -s ./clock.svg ./org.gnome.clocks.svg
ln -s ./gparted.svg ./org.gnome.baobab.svg
ln -s ./zoom.svg ./org.gnome.Totem.svg
ln -s ./imageviewer.svg ./org.gnome.Loupe.svg
ln -s ./kde-im-log-viewer.svg ./org.gnome.Logs.svg
ln -s ./multimedia-photo-manager.svg ./org.gnome.Snapshot.svg
ln -s ./password-manager.svg ./org.gnome.seahorse.Application.svg
```
