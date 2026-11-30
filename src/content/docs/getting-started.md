---
title: Getting started
description: Install Mirada on macOS, Windows or Linux, open a photo or a folder, and learn the handful of keys that do most of the work.
category: Getting started
order: 2
---

## Install

Every release has installers for each platform on the
[releases page](https://github.com/adriandeleon/Mirada/releases/latest). Each registers Mirada for
the image types it opens, so it appears under "Open With" for a photo.

| Platform | File | How |
| --- | --- | --- |
| macOS, Apple silicon | `Mirada-<version>-macos-arm64.dmg` | Open it and drag Mirada to Applications |
| macOS, Intel | `Mirada-<version>-macos-x64.dmg` | The same |
| Windows | `Mirada-<version>-windows-x64.msi` | Run it |
| Debian, Ubuntu | `Mirada-<version>-linux-x64.deb` (or `arm64`) | `sudo apt install ./Mirada-*.deb` |
| Fedora, openSUSE | `Mirada-<version>-linux-x64.rpm` (or `arm64`) | `sudo dnf install ./Mirada-*.rpm` |
| Any Linux | `Mirada-<version>-linux-x64.tar.gz` (or `arm64`) | Unpack it anywhere and run `bin/Mirada` |

The Linux packages install on Debian 12 and Ubuntu 22.04 and anything newer.

### With apt, kept up to date

On Debian, Ubuntu and their derivatives, Mirada is in the [Vitrina](https://vitrina-project.dev)
apt repository, for amd64 and arm64. Add the repository once:

```bash
sudo install -d -m 0755 /etc/apt/keyrings
curl -fsSL https://vitrina-project.dev/vitrina.asc | sudo tee /etc/apt/keyrings/vitrina.asc > /dev/null
sudo tee /etc/apt/sources.list.d/vitrina.sources > /dev/null <<'EOF'
Types: deb
URIs: https://vitrina-project.dev/apt
Suites: stable
Components: main
Architectures: amd64 arm64
Signed-By: /etc/apt/keyrings/vitrina.asc
EOF
sudo apt update
```

Then install Mirada:

```bash
sudo apt install mirada
```

From then on, `sudo apt upgrade` brings each new release.

### The first launch

- **macOS**: from 0.4.0 the dmg is signed and notarized by Apple, so Mirada opens like any other
  app. Releases before 0.4.0 are not notarized, and macOS refuses their first launch: open
  **System Settings → Privacy & Security**, find Mirada near the bottom, and choose **Open
  Anyway**.
- **Windows**: the installer is not signed yet, so SmartScreen warns about an unknown publisher
  once: choose **More info → Run anyway**.

### Checking a download

From 0.4.0, each release carries `checksums_sha256.txt`, signed as `checksums_sha256.txt.asc`
with the key published beside it, `mirada-signing-key.asc`. To check every file you downloaded:

```bash
gpg --import mirada-signing-key.asc
gpg --verify checksums_sha256.txt.asc
sha256sum -c --ignore-missing checksums_sha256.txt
```

Each Linux package also has its own signature beside it (`.asc`), and every file has a build
provenance attestation: `gh attestation verify <file> --repo adriandeleon/Mirada`. Releases
before 0.4.0 name the checksums `SHA256SUMS` and `SHA256SUMS.asc`.

## Open something

- **Double-click a photo** in your file manager, once Mirada is its viewer, or choose it under
  Open With.
- **Drop a file or a folder** on Mirada's window.
- **Open…** (<kbd>Ctrl+O</kbd>, <kbd>⌘O</kbd> on a Mac) picks an image, or a folder.
- **Open Recent…** (<kbd>Ctrl+Shift+O</kbd>) lists the last ten folders you opened.
- **From a shell**, give it the file or folder. The deb puts `mirada` on your path
  (`mirada ~/Pictures/photo.jpg`); from the rpm the launcher is `/opt/mirada/bin/Mirada`.

An empty window has **Open Image**, **Open Folder** and, once there is a recent folder, **Open
Recent** buttons, each with its key under it from the keymap in use.

Opening a file opens its whole folder, starting at that file. Opening a folder starts at its first
image. Opening several files at once (`mirada a.jpg b.jpg c.jpg`) steps through just those, and a
folder among them adds its images.

### The command line

| Option | Does |
| --- | --- |
| `-h`, `--help` | Print the options, and exit |
| `-v`, `-V`, `--version` | Print the version, build, commit and Pauta edition, and exit |
| `--config-dir <dir>` | Keep settings and bookmarks in `<dir>` instead of `~/.mirada` |
| `--dev` | Keep them in `~/.mirada-dev`, apart from your own |
| `--new-instance` | Start a window of its own, even when Mirada is running |
| `--report` | Write `problem-report.txt` in the current folder, open a prefilled GitHub issue with it, and exit: for when Mirada will not start |
| `--` | What follows is a file, even if it starts with `-` |

One Mirada runs per config folder: a second launch hands its files to the running one, which comes
to the front. An option Mirada does not know stops it, with one dash as with two: `mirada -x` names
`-x`, points to `mirada --help` and exits with status 2. On Windows these print in the console they
were typed in.

## The keys that do most of the work

| Key | Does |
| --- | --- |
| <kbd>→</kbd> <kbd>Space</kbd> | Next image |
| <kbd>←</kbd> <kbd>Backspace</kbd> | Previous image |
| <kbd>+</kbd> <kbd>-</kbd> | Zoom in and out |
| <kbd>0</kbd> <kbd>1</kbd> | Fit to the window, actual size |
| <kbd>R</kbd> | Rotate right (<kbd>Shift+R</kbd> left) |
| <kbd>I</kbd> | The properties sidebar |
| <kbd>T</kbd> | The thumbnail strip |
| <kbd>F</kbd> | Full screen |
| <kbd>Ctrl+Shift+P</kbd> | The command palette, for everything else |

On a Mac, <kbd>⌘</kbd> takes <kbd>Ctrl</kbd>'s place. The [Keybindings](/keybindings) page has
them all.

## The window

The title bar names the folder and the file; the window's title, as the taskbar and the window
switcher show it, is "photo.jpg — Holiday — Mirada", with ● in front while an edit is not saved. On Windows and Linux it also carries the menus, File,
Edit, Image, View, Go, Bookmarks and Help, as a Mac's menu bar does; <kbd>F10</kbd> or <kbd>Alt</kbd>
opens them from the keyboard. Each row shows its key, and one that cannot run now stays, greyed, and
says why. **Settings › General › Menu bar in the title bar** turned off puts them in a bar of their
own under the system's title bar, from the next start. Move the pointer over the image for the
floating previous, next and zoom controls; they fade when the pointer rests. Right-click the image
for a menu of what you can do to it. **Quit Mirada** (<kbd>Ctrl+Q</kbd>, <kbd>⌘Q</kbd> on a Mac)
ends the File menu; like closing the window, it asks first about an edit not yet saved.

![Mirada showing a photo of a bay at dusk, the menus and the folder and file name in the title bar, the previous, next and zoom controls over the image, and the thumbnail strip along the bottom](/screenshots/docs/window.jpg "The window: the header bar, the image with its floating controls, and the thumbnail strip (T).")

Next: [Viewing](/docs/viewing).
