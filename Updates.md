Aperture checks for a new version every six hours, or right away with *Settings → Updates → Check for updates*. When
one is there, the Dashboard says so, and *Install update* installs it without asking for a password.

What happens during an update:

1. Aperture downloads the package for its system and checks its SHA-256 against the release feed.
2. The updater stops Aperture and saves a copy of the database in `backups/before-update`.
3. It switches to the new version and starts it.
4. If the new version doesn't come up within a minute, the previous version and its database come back by themselves.
   The details are in `logs/update.log`.

Running a newer installer over an existing installation does the same and keeps all data.

Versions look like `2026.10.20-58-ed1231e`: the date, the build number and the commit. The build number only grows,
and that's what Aperture compares to tell whether a release is newer.

Installed copies only see releases that have been promoted: see [Releasing](Releasing).
