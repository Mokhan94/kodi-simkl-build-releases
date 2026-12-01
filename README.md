# Kodi Simkl Build — Update Channel

Public update metadata and release assets for the Kodi Simkl Build.

**New to the build? [Follow the step-by-step installation guide](INSTALL.md).**

This repository intentionally does **not** contain the complete Kodi profile,
private build source, credentials, viewing history, scraper/provider packages,
or bundled third-party add-ons. Its purpose is to provide an anonymously
readable update manifest and carefully scoped release assets to installed
copies of **Build Setup**.

## Channel

- Manifest: `manifest.json`
- Current build version: [Latest release](https://github.com/Mokhan94/kodi-simkl-build-releases/releases/latest)
- Minimum Kodi version: 21

Release packages are ZIP files whose installable files are contained under a
`payload/` directory. Clients verify the SHA-256 value in the manifest before
installation and preserve account settings, databases, logs, profiles, Kodi
sources, and updater state.

The [Kodi installer source](https://mokhan94.github.io/kodi-simkl/) lists the current installer ZIP.
