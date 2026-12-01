---
title: Mirada 0.5.0 released
description: "Print on the image's right-click menu, menu rows that answer a click anywhere, and highlighted menu rows you can read in Caret & Ink."
date: 2026-12-01
version: 0.5.0
---

Mirada 0.5.0 is a small release, a day after 0.4.0: it puts Print where your pointer already is,
and fixes two things about the menus that 0.4.0's new title-bar menus brought to light.

## Download

From the [release page](https://github.com/adriandeleon/Mirada/releases/tag/v0.5.0):

- **macOS**: the `macos-arm64` DMG for Apple silicon, `macos-x64` for Intel, signed and notarized.
- **Windows (x64)**: the MSI. It is not signed yet, so SmartScreen asks once: **More info → Run
  anyway**.
- **Linux (x64 and ARM64)**: the deb, the rpm, the tar.gz or the AppImage. With the
  [Vitrina apt repository](/docs/getting-started#with-apt-kept-up-to-date) added,
  `sudo apt upgrade` brings it.

As before, `checksums_sha256.txt` is signed, and every download carries its build provenance: see
[Checking a download](/docs/getting-started#checking-a-download).

## New

- **Print is in the image's right-click menu**, under Copy, as well as in the File menu and the
  palette. See [Print](/docs/files#print).

## Fixed

- **A click anywhere on a menu row chooses it.** A click on a row's edge, or to the right of a
  short key, used to highlight the row and do nothing, leaving the menu open. The whole row now
  answers, in the menu bar and the right-click menus alike.
- **A highlighted menu row's icon and key are readable in Caret & Ink**, the default theme. In
  light and dark alike they turned nearly the colour of the highlight under the pointer; they now
  keep the row's colours.

Every entry, in full, is on [What's new](/whats-new).
