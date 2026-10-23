Aperture runs on the photographer's own computer, as that user, at an address that only this computer can reach
(`http://localhost:<port>`). The *Aperture* entry in Applications, the Start menu or the applications menu knows the
address, so nobody needs to remember it. None of the installers need administrator rights beyond what the system's own
installer asks for.

## macOS

1. Download [Aperture-Installer.pkg](https://github.com/amir-begic/aperture/releases/latest/download/Aperture-Installer.pkg)
   and double-click it.
2. The installer isn't signed, so the first time macOS refuses it ("Apple could not verify…"). Click *Done*, open
   *System Settings → Privacy & Security* and click *Open Anyway* next to the message about the package.
3. Click through the installer. The password it asks for is the Mac's usual one.

*Aperture* in Applications opens it in its own window if Chrome, Edge, Brave or Chromium is installed. Without one of
them it opens in Safari, where *File → Add to Dock* gives it a window of its own. If such a window says it can't
connect, start Aperture through *Aperture* in Applications.

## Windows

1. Download [Aperture-Setup.exe](https://github.com/amir-begic/aperture/releases/latest/download/Aperture-Setup.exe)
   and double-click it.
2. The setup isn't signed, so the first time SmartScreen warns about it ("Windows protected your PC"). Click
   *More info*, then *Run anyway*.
3. Click through the setup. It installs into `%LOCALAPPDATA%\Aperture` and adds *Aperture* to the Start menu, and to
   the desktop if you tick that.

*Aperture* in the Start menu opens it in its own window, using Edge's app mode.

## Linux

```bash
tar -xzf aperture-…-linux-x64.tar.gz
./aperture-…/install.sh
```

This installs into `~/.local/share/aperture`, sets up systemd user units and adds *Aperture* to the applications menu.
It opens in its own window with Edge, Chrome, Chromium or Brave, otherwise in the default browser.

## The first start

Aperture opens by itself after installing and asks for two things:

1. **Your login:** a username and password for Aperture.
2. **Your business:** name, address, contact details and IBAN, which go on every invoice. Notifications need the
   email. *Skip for now* goes straight to Aperture, and the Dashboard reminds you until the details are complete. VAT,
   the usual delivery time and depreciation are under *Settings*.

## Running only while it's used

Aperture starts when you log in, sends any notifications that are due, looks for updates, and stops five minutes
later unless its window is open. After that, it stops a minute after its last window is closed. Opening it from the
Start menu, Applications, the Dock or the applications menu starts it again within a few seconds. If it crashes, it's
restarted. An update that's downloading is never cut off, and the daily backup runs on its own schedule either way.

## The install folder

| macOS | Windows | Linux |
|---|---|---|
| `~/Aperture` | `%LOCALAPPDATA%\Aperture` | `~/.local/share/aperture` |

```
app                 the current version (a link into releases)
releases/           the last three versions
data/               database, uploaded files, login: the business data
backups/            the daily backup, and database copies from before each update and restore
logs/               aperture.log, backup.log, update.log
aperture.json       port, data folder and update feed
```

Installing again over an existing installation repairs it and keeps all data.
