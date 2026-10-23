| Problem | What to do |
|---|---|
| The installer failed | macOS: *Console → Log Reports → install.log*, search for `Aperture`. Windows: `%LOCALAPPDATA%\Aperture\logs\install.log`. Linux: the terminal shows what went wrong. |
| Aperture isn't reachable | Open it from the Start menu, Applications or the applications menu: that starts it if it isn't running. If that doesn't help, look in `logs/aperture.log` in the [install folder](Installing#the-install-folder), and check whether it runs: macOS `launchctl print gui/$UID/ch.aperture.web`, Windows *Task Scheduler → Aperture*, Linux `systemctl --user status aperture`. Installing again repairs the setup and keeps all data. |
| "Port … is in use by another program" | Another program uses Aperture's port. Close it and install again, or install again with `--port <port>` (see [Commands](Commands)). After a port change, log in again, turn notifications on again and add the calendar feed again. |
| Forgot the password | Delete `data/keys/login.json` in the install folder, restart Aperture (or log out and in) and create a new login. All data stays. |
| Notifications don't arrive | They need your email under *Settings → Contact*, and only go out while Aperture runs. *Settings → Notifications → Send a test* checks that they work. |
| Restoring a backup | See [Backups](Backups#restoring). |
| Removing Aperture | See [Uninstalling](Uninstalling). |
