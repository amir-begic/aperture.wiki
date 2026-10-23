For whoever looks after Aperture. You publish the releases it installs, and installed copies only get the versions
you've promoted, so they only get what you've tried.

## How releases work

- **Every push to `main`** runs the tests and publishes a **pre-release**: a self-contained package per system,
  `latest.json` (the version and, per system, the download and its SHA-256), and the installers built around the
  packages on a macOS and a Windows runner (`.github/workflows/release.yml`). Installed copies never see pre-releases.
  Pushes that only change docs don't make a release, and only the last five pre-releases are kept.
- **Promoting** makes a release the repository's *latest* one, which is what installed copies read:
  *Actions → Promote → Run workflow* (`.github/workflows/promote.yml`). Leave the version empty for the newest
  release, or enter one of the last five. It needs both installers, so wait for that release's run to finish first.

No token or secret is needed: the workflows use the repository's own. These addresses always point at the latest
promoted release, so the download links never need changing:

- macOS: `https://github.com/amir-begic/aperture/releases/latest/download/Aperture-Installer.pkg`
- Windows: `https://github.com/amir-begic/aperture/releases/latest/download/Aperture-Setup.exe`
- Linux: `https://github.com/amir-begic/aperture/releases/latest`
- The update feed: `https://github.com/amir-begic/aperture/releases/latest/download/latest.json`

Installed copies find a promoted release within six hours (see [Updates](Updates)). Only promote versions you've used
for a while yourself.

## Signing the installers (optional)

Unsigned, the installers need the one-time *Open Anyway* (macOS) or *Run anyway* (Windows). Signing removes that.

- **macOS:** an Apple Developer account (USD 99 a year) for a *Developer ID Installer* certificate, plus Apple's
  notarization. By hand, on a Mac, with a release package from GitHub:
  ```bash
  APERTURE_PKG_IDENTITY="Developer ID Installer: <Your Name> (<TEAMID>)" \
    deploy/macos/pkg/build-pkg.sh aperture-…-osx-arm64.tar.gz https://github.com/amir-begic/aperture/releases/latest/download/latest.json
  xcrun notarytool submit artifacts/Aperture-Installer.pkg --keychain-profile <profile> --wait
  xcrun stapler staple artifacts/Aperture-Installer.pkg
  ```
- **Windows:** a code-signing certificate, or Azure Trusted Signing (about USD 10 a month), to sign
  `Aperture-Setup.exe` with `signtool`. SmartScreen trusts a new signature after some downloads.

The release workflow builds both unsigned. Signing there would need the certificates as repository secrets; until
then, sign by hand and replace the release's installer with the signed one.
