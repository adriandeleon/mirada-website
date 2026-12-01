---
title: Mirada 0.4.0 released
description: "A notarized Mac download and an apt repository, keys you choose for every command, bookmarks and notes, Print, five languages, and an edit that survives a crash."
date: 2026-11-30
version: 0.4.0
---

Mirada 0.4.0 is the largest release yet: the Mac download is notarized, Linux has an apt
repository, every command's keys are yours to choose, and Mirada now speaks six languages.

## Download

From the [release page](https://github.com/adriandeleon/Mirada/releases/tag/v0.4.0):

- **macOS**: the `macos-arm64` DMG for Apple silicon, `macos-x64` for Intel. Open it and drag
  Mirada to Applications. It is signed and notarized by Apple, so it opens like any other app, with
  no trip to Privacy & Security.
- **Windows (x64)**: the MSI. It is not signed yet, so SmartScreen asks once: **More info → Run
  anyway**.
- **Linux (x64 and ARM64)**: the deb, the rpm, the tar.gz, or the new AppImage. On Debian and
  Ubuntu, add the [Vitrina apt repository](/docs/getting-started#with-apt-kept-up-to-date) once,
  `sudo apt install mirada`, and `sudo apt upgrade` brings each release after this one.

The checksums are now `checksums_sha256.txt`, signed with the key beside it, every Linux file has
its own signature, and every download its build provenance: see
[Checking a download](/docs/getting-started#checking-a-download).

## New

- **Every command's keys are yours.** Settings → Keys lists every command with its keys; choose one,
  press a new key, and Mirada says first if another command has it. See
  [Your own keys](/docs/keyboard#your-own-keys).
- **Keymaps from the editors you know**: IntelliJ IDEA, VS Code, Sublime Text and Emacs, beside
  Mirada's own. See [Keymaps](/docs/keyboard#keymaps).
- **Bookmarks and notes** on images and folders, in a window of their own. See
  [Bookmarks](/docs/bookmarks).
- **Print…**, in the File menu and the palette, prints the image as it stands on screen through
  your desktop's own print dialog.
- **An unsaved edit survives a crash.** While you crop, turn or flip, Mirada keeps a copy; the next
  start offers to reopen it, still unsaved. The editor has a right-click menu too. See
  [Editing](/docs/editing).
- **Mirada speaks Spanish, Portuguese, French, Italian and German**, and dates and numbers follow
  your region.
- **Settings has pages and a search**, its on/off rows are switches, and every setting is in the
  command palette. See [Settings](/docs/settings).
- **The panels and the zoom come back** as you left them, and where the window was is kept apart
  from your settings.
- **The whole interface can be made larger or smaller**, there is a high-contrast theme, motion
  follows the system's setting, a screen reader names every control, and F6 moves between the image
  and the panels.
- **Help → Doctor** checks what Mirada needs from your system, **Report a Problem…** writes a report for
  you to read and edit before it opens a GitHub issue (nothing is sent by itself), and Mirada says
  when a newer release is out.
- **The menus are in the title bar** on Windows and Linux, as in a Mac's menu bar, each command
  shows its key, and there is a status bar along the bottom.

## Changed

- **Mirada wears Caret & Ink by default**, and Editora Light and Editora Dark join the themes.
- **Settings and bookmarks are JSON files now**, in `~/.mirada` on every system; your old ones are
  converted once, and a file written by a newer Mirada is kept rather than overwritten.
- **Opening a folder, sorting and renaming no longer hold up the window**, and stepping through a
  folder of thousands of images costs the same as through a small one.
- **A saved edit keeps the photo's XMP**, and a saved TIFF its EXIF and colour profile.

## Fixed

- **On macOS, Settings and About are in the Mirada menu**, where a Mac keeps them.
- **An image too large for the memory left is refused with a message** instead of failing.
- **A settings or bookmarks file that will not read is no longer lost.**
- **Menus close on a click anywhere outside them**, and the click is no longer lost.

Everything else, all 185 entries, is on [What's new](/whats-new).
