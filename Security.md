## What's protected

- **Only that computer can reach Aperture.** It listens on `localhost`, so nothing on the network, not even the home
  Wi-Fi, can connect to it. That's also why there's no phone app.
- **Every page and file needs the login,** except `/health`, which only answers `ok`. The password is kept hashed.
- **The setup page** (`/setup`) only exists until there's a login, and only answers that computer. The installer opens
  it right away. Until it's filled in, another user account on the same computer could claim it first.
- **Files are served by number,** never by path, and uploaded files get generated names. The program, its settings
  and the database can't be downloaded.
- **Nothing can be run through Aperture:** it has no page that runs commands.
- **Aperture runs as the user,** not as an administrator, with no system services. On macOS and Linux, `data` and
  `backups` are readable only by that user; on Windows, the user folder already is.
- **Updates only install release packages** that Aperture downloaded from the feed and checked against the feed's
  SHA-256.
- **Notifications are end-to-end encrypted.** They go through the browser's push service (Apple's, Google's,
  Microsoft's, …), which passes them on but can't read them.

## Things to know

- **The release packages are public**, like the code.
- **Wrong passwords aren't locked out.** Each failed login waits a second, which slows guessing down but doesn't stop
  it. Use a long password.
- **Encrypt the disk** (FileVault on a Mac, BitLocker or Device Encryption on Windows, LUKS on Linux): the data folder
  holds receipts, invoices and client details.
