Uninstalling stops Aperture and removes the program, its background services and the *Aperture* entry in
Applications, the Start menu or the applications menu. Your data stays unless you ask for it to go too, so installing
again later carries on where you left off. Before you remove the data, you may want a copy:
*Settings → Backups → Download a backup*.

| | Keep the data | Remove everything |
|---|---|---|
| macOS, in Terminal | `~/Aperture/app/deploy/macos/uninstall.sh` | `~/Aperture/app/deploy/macos/uninstall.sh --remove-data` |
| Windows | *Settings → Apps → Installed apps → Aperture → ⋯ → Uninstall*, then *No* when it asks about your data | the same, then *Yes* |
| Linux, in a terminal | `~/.local/share/aperture/app/Aperture.Web uninstall` | `~/.local/share/aperture/app/Aperture.Web uninstall --remove-data` |

*Remove everything* also deletes the database, all uploaded files, the login, the backups, the logs and the settings.
It can't be undone. It only deletes what Aperture created, so a file of your own in the install folder stays.

**What stays either way:**
- Backups you downloaded, or that a backup of your user folder made.
- What the browser keeps for Aperture's address: to clear it, remove the site data for `localhost` in the browser's
  settings.
- On a Mac, the record that the installer ran. It's harmless; `sudo pkgutil --forget ch.aperture.installer` removes
  it.

## If uninstalling fails

For example because the installation is already half removed, remove the pieces by hand:

```bash
# macOS
for agent in web updater backup; do launchctl bootout gui/$UID/ch.aperture.$agent 2>/dev/null; done
rm -f ~/Library/LaunchAgents/ch.aperture.*.plist
rm -rf ~/Applications/Aperture.app ~/Aperture          # ~/Aperture holds the data: leave it to keep that

# Linux
systemctl --user disable --now aperture.service aperture-updater.path aperture-backup.timer
rm -f ~/.config/systemd/user/aperture* ~/.local/share/applications/aperture.desktop
systemctl --user daemon-reload
rm -rf ~/.local/share/aperture                         # holds the data: leave it to keep that
```

```powershell
# Windows (PowerShell). If the entry in Settings → Apps fails, run its uninstaller directly first:
#   & "$env:LOCALAPPDATA\Aperture\unins000.exe"
Get-ScheduledTask -TaskName "Aperture*" | Unregister-ScheduledTask -Confirm:$false
Stop-Process -Name Aperture.Web -ErrorAction SilentlyContinue
Remove-Item "$([Environment]::GetFolderPath('Programs'))\Aperture.*", "$([Environment]::GetFolderPath('Desktop'))\Aperture.*"
Remove-Item -Recurse "$env:LOCALAPPDATA\Aperture"       # holds the data: leave it to keep that
```
