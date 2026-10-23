## The daily backup

Aperture backs itself up after login and at 13:00, or when the computer is next on. The backup goes to
`backups/Aperture Backup` in the [install folder](Installing#the-install-folder) and holds:

- a copy of the database per day, kept for 90 days, and the one from the 1st of each month kept for good (Swiss law
  requires business records to be kept for 10 years);
- all uploaded files and the login.

These copies are always consistent, unlike the live database. They're on the same disk, though, so they help after a
mistake or a damaged database, not after losing the computer.

*Settings → Backups* shows the last backup and any problems. The Dashboard warns when the last one is more than 36
hours old.

## A copy somewhere else

*Settings → Backups → Download a backup* downloads everything as one ZIP: the database and all uploaded files, with a
note on how to restore it. Keep it on an external drive or in the cloud, or use it to move to a new computer, also
from one system to another.

A backup of the user folder, such as **Time Machine** on a Mac or **File History** on Windows, takes the daily backup
along by itself.

## Restoring

`Aperture.Web restore` takes a downloaded ZIP, or a daily copy from `Aperture Backup/database`. It keeps the current
database in `backups/before-restore`, puts the backup in place and restarts Aperture. On a new computer, install
Aperture and create a login first.

```bash
# macOS
~/Aperture/app/Aperture.Web restore ~/Downloads/"Aperture backup 2026-10-22.zip"
# Linux
~/.local/share/aperture/app/Aperture.Web restore ~/Downloads/"Aperture backup 2026-10-22.zip"
```

```powershell
# Windows (PowerShell)
& "$env:LOCALAPPDATA\Aperture\app\Aperture.Web.exe" restore "$env:USERPROFILE\Downloads\Aperture backup 2026-10-22.zip"
```
