---
title: Installation
description: Install peakmark from npm, with the installer for macOS, Linux or Windows, or from crates.io.
order: 1
---

## From npm

```bash
npm install --save-dev peakmark
npx peakmark check
```

The package `peakmark` ships the binaries of the GitHub release of the same version for macOS
(arm64, x64) and Linux (arm64, x64, statically linked). They are checked against the release's
`sha256.sum` and build provenance before the package is published, and the package is published
with npm provenance (`npm audit signatures` checks it). On Windows, use the installer below.

## With the installer

On macOS or Linux:

```bash
curl --proto '=https' --tlsv1.2 -LsSf https://github.com/casoon/peakmark/releases/latest/download/peakmark-installer.sh | sh
```

On Windows (x64 and arm64), in PowerShell:

```powershell
powershell -ExecutionPolicy Bypass -c "irm https://github.com/casoon/peakmark/releases/latest/download/peakmark-installer.ps1 | iex"
```

Both installers take the latest release, verify its SHA-256 checksum and put `peakmark` into
`~/.local/bin` (or `$XDG_BIN_HOME`), adding that directory to `PATH` if it is missing. Set
`PEAKMARK_UNMANAGED_INSTALL=<dir>` to install elsewhere without touching `PATH`. To pin a release,
replace `latest/download` with `download/vX.Y.Z`.

## From crates.io

```bash
cargo install peakmark
```

## From a release binary

Official binaries come only from the GitHub releases of `casoon/peakmark`, built there by the
release workflow, never on a developer machine. The archives are named
`peakmark-TARGET.tar.gz` (`.zip` on Windows) and hold a folder `peakmark-TARGET/` with the binary.
Each archive has a `.sha256` next to it, the release lists every file in `sha256.sum`, and every
file has signed build provenance. To verify a download by hand:

```bash
shasum -a 256 -c peakmark-aarch64-apple-darwin.tar.gz.sha256
gh attestation verify peakmark-aarch64-apple-darwin.tar.gz --repo casoon/peakmark
```

## From a checkout

```bash
cargo install --path .
```

## Requirements

Scenarios run in Node.js, so `node` has to be on the `PATH`. A configuration without scenarios
needs no Node.
