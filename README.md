# Lettra release binaries

Public download home for **Lettra**, a pen plotter for writing on already-printed parts.

The application source is private. This repository exists so the macOS and Windows builds can be downloaded without credentials and so the Homebrew cask can fetch them. No source code is published here.

## Downloads

See [Releases](https://github.com/xperiments/lettra-bin/releases/latest).

- macOS: `Lettra-<version>-universal.dmg` — Developer ID signed and notarized
- Windows: `Lettra-Setup-<version>-x64.exe` (installer) or `Lettra-Portable-<version>-x64.exe` (no install)

Each release also carries SHA-256 checksums for the disk image and the Windows executables.

## Homebrew

```sh
brew install --cask xperiments/tap/lettra
```

The cask lives in [xperiments/homebrew-tap](https://github.com/xperiments/homebrew-tap) once it is bootstrapped.
