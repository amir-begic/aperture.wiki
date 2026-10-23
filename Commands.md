Everything the installers, the updater and the backup do is a command of the program, so you can also run it by hand,
for example to repair an installation or restore a backup. The program is `app/Aperture.Web` in the
[install folder](Installing#the-install-folder) (`Aperture.Web.exe` on Windows).

| Command | What it does |
|---|---|
| `install` | Sets up the release it belongs to, the services that start Aperture at login, run the backup and install updates, and the *Aperture* entry that opens it. Safe to run again: it keeps all data, and repairs an installation or changes its settings. |
| `update [<package>]` | Installs a release package (`aperture-…-<system>.tar.gz`), or without one the update Aperture downloaded. Goes back to the previous version if the new one doesn't start. |
| `backup` | Runs the daily backup now. |
| `restore <backup>` | Puts a backup in place: a downloaded ZIP, its unpacked folder, or a daily copy. The current database is kept in `backups/before-restore`. |
| `uninstall [--remove-data]` | Stops Aperture and removes its services and program. Data, backups and logs stay unless `--remove-data` is given. |

| Option | For | Meaning |
|---|---|---|
| `--home <folder>` | all | The install folder, if it's not the usual one. `APERTURE_HOME` does the same. |
| `--feed <url>` | `install` | Where to look for updates: the `latest.json` of the latest release. Default: the installation's current one, else the one the release was built with. |
| `--port <port>` | `install` | The port Aperture listens on. Default: the installation's current one, else the first free one from 29873. An installation never moves to another port by itself, since its login, notifications, shortcuts and calendar feeds belong to that address. |
| `--no-open` | `install` | Don't open Aperture afterwards. `APERTURE_NO_OPEN=1` does the same. |
| `--desktop-shortcut` | `install` | On Windows, also put *Aperture* on the desktop. |
| `--remove-data` | `uninstall` | Also delete the data, uploaded files, login, backups, logs and settings. It can't be undone. On Windows, the uninstaller in *Settings → Apps* asks instead. |

On Windows the program has no console window, so it writes what it does to `logs/<command>.log` instead.
