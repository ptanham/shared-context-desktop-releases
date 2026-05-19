# Shared Context — Desktop Releases

This repository hosts release artifacts for the [Shared Context](https://sharedcontext.ai) desktop app.

The desktop app source lives in a private monorepo; only the compiled, signed, and notarized release binaries are published here so the `electron-updater` auto-update feed can read them without authentication.

## Install

Download the latest `.dmg` from the [Releases page](https://github.com/ptanham/shared-context-desktop-releases/releases/latest).

- Apple Silicon: `Shared Context-<version>-arm64.dmg`
- Intel: `Shared Context-<version>.dmg`

Or via Homebrew Cask (coming soon).

## Auto-updates

Once installed, the app checks this repository for new releases automatically.
