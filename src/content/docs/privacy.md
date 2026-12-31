---
title: Privacy policy
description: What Mirada keeps on your computer and why, how long it stays and how to delete it, and the one request it makes over the network, the update check.
category: Help
order: 12
---

*Last updated: 31 December 2026. Applies to the Mirada desktop app on Linux, macOS and Windows.*

Mirada is a free, open source image viewer made by Adrián De León. It has no account, no ads, no
telemetry and no crash reporting. What it remembers stays in files on your computer, and its
developer never receives them.

## What Mirada keeps on your computer

Everything is in one folder, `~/.mirada` (your home folder's `.mirada`), or the one you name with
`--config-dir` or `MIRADA_CONFIG_DIR`. Mirada 0.3.0 and earlier used
`~/Library/Application Support/Mirada` on macOS and `%APPDATA%\Mirada` on Windows.

| File | What is in it | Why | How long |
| --- | --- | --- | --- |
| `settings.json` | Your preferences: theme, language, keys, the folder's order | To start as you set it | Until you delete it |
| `bookmarks.json` | The images and folders you bookmarked, by their full path, and the notes you wrote on them | To show your bookmarks and notes | Until you remove the bookmark or note |
| `session.json` | The window's place, which panels were open, the last ten folders you opened, the path and zoom of the last image you left zoomed in, and when the update check last ran | To come back as you left it | Replaced as you use Mirada |
| `recovery/` | An edit you have not saved yet: the image's path and the turns, flips and crop, not the picture | To offer the edit back after a crash | Until you save, discard or close the edit |
| `mirada-session.log`, `mirada-session.prev.log` | What Mirada logged in this session and the one before, which can include the paths of files it could not open | To find out what went wrong | Replaced at each start |
| `mirada-session-<number>.log` | The same, for a second Mirada running at the same time as the first | To find out what went wrong | Until you delete it |

While it runs, Mirada also keeps `instance.lock` and `instance.sock` there, which let a second launch
find the first; they hold nothing about you. A settings, session or bookmarks file that Mirada converts or cannot read is kept beside the new one
with a name ending in `.bak`, until you delete it. Mirada 0.3.0 kept only a settings file, with the
window's place and the recent folders in it.

These are plain files with no encryption of their own: anyone who can read your home folder can read
them.

## Your images

Mirada reads the images you open, and what is stored in them (the camera, the date, the place), to
show them to you. It keeps no library and uploads nothing. It changes, renames, moves or prints a file only
when you ask.

## What Mirada sends

**The update check.** From 0.4.0, at most once a day, a few seconds after the first image is up,
Mirada asks GitHub (`api.github.com`) for its latest release, to say when a newer one is out. The
request says that it comes from Mirada and which version. Like any web request, it also shows GitHub your IP
address. It says nothing about you, your files or your settings. GitHub handles it under
[its own privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).
Mirada never downloads or installs an update by itself.

To turn it off, switch off **Check for updates** in **Settings › General**. **Check for Updates** still asks
GitHub when you choose it. Mirada 0.3.0 and earlier make no network requests at all.

**A problem report, if you ask for one.** The report has your version, your system, your settings and
the end of the log, with your home folder, your name, e-mail addresses and tokens taken out where
Mirada recognises them. It opens in your browser as a GitHub issue form with the report filled in, so
GitHub receives that text as the page loads; it becomes public only if you submit the issue.

- **Help › Report a Problem…** shows you the report first, to read and edit, and opens the form only
  when you say so. It also puts the report on the clipboard.
- `mirada --report`, typed in a terminal, writes the report to `problem-report.txt` and opens the form
  straight away.

**Links you click** open in your browser, under the privacy policy of the site they lead to.

Mirada sends nothing else, and sells or shares nothing.

## See it, move it, delete it

- **See it**: the files are plain text; open them in any editor.
- **Take it with you**: Export Configuration, in Settings, saves your settings and bookmarks as a
  `.zip`. The recent folders, the logs and unsaved edits are left out.
- **Delete one bookmark or note**: in the [Bookmarks and Notes](/docs/bookmarks) window.
- **Forget the recent folders**: quit Mirada and delete `session.json`.
- **Delete everything**: quit Mirada and delete the `.mirada` folder. Uninstalling Mirada leaves
  that folder in place, so delete it yourself if you want nothing left. On macOS and Windows, delete
  the folder that 0.3.0 and earlier used too, if it is still there.

## Changes and questions

If what Mirada keeps or sends changes, this page changes with it, and the date at the top says when.
Earlier versions are in the
[website's history](https://github.com/adriandeleon/mirada-website/commits/main/src/content/docs/privacy.md).

Questions: [open an issue](https://github.com/adriandeleon/Mirada/issues). Issues are public, so
leave private details out.
