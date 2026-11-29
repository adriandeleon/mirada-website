---
title: Keyboard and the palette
description: How Mirada's keys are chosen, the keymaps, the command palette and its own keys, Go to Image and Open Recent, the Mac's keys, and changing any command's keys, the palette's included.
category: Make it yours
order: 9
---

Everything Mirada does can be done without the mouse. Every command has one name and at most one
key, declared once in the app, so the palette, the right-click menu, the Mac's menu bar and the
Keyboard Shortcuts window (<kbd>Ctrl+?</kbd>) always agree. The [Keybindings](/keybindings) page
lists them all.

## How the keys are chosen

- **Bare keys for looking.** An image viewer has no text to type into, so stepping, zooming,
  turning and the panels are single keys: arrows, <kbd>+</kbd>, <kbd>R</kbd>, <kbd>I</kbd>,
  <kbd>T</kbd>. Several are GNOME Image Viewer's.
- **<kbd>Ctrl</kbd> for files and windows**: Open, Copy, Close, Settings. <kbd>⌘</kbd> on a Mac.
- **A Mac has its own for a few**, because its keyboard has no forward Delete and its function keys
  are brightness and volume: <kbd>⌘⌫</kbd> moves to the Trash, <kbd>Return</kbd> renames,
  <kbd>⌘I</kbd> shows the properties, <kbd>⌘R</kbd> and <kbd>⌘L</kbd> rotate and <kbd>⌃⌘F</kbd> is
  full screen, as in Preview and Finder. Mirada's own keys work there too, and <kbd>Backspace</kbd>
  alone always steps back: it never deletes anything.
- **<kbd>F6</kbd> moves between the image and the panels.** **Next Region** and **Previous Region**
  (<kbd>F6</kbd> and <kbd>Shift+F6</kbd>, or <kbd>Alt+Page Down</kbd> and <kbd>Alt+Page Up</kbd>)
  take the focus from the image to the thumbnail strip and the properties sidebar while they are
  open, and ring the one it is in. A screen reader reads where you are; the keys still step, zoom
  and turn the image wherever the focus is.

## Keymaps

**Settings › Keys › Keymap** chooses the keys Mirada starts from, and your own go on top of them:

- **CUA**, Mirada's own, described above; the default.
- **Emacs**: <kbd>N</kbd> and <kbd>P</kbd> step, <kbd>C-s</kbd> goes to an image, <kbd>C-g</kbd>
  cancels, <kbd>C-n</kbd> and <kbd>C-p</kbd> move in the palette and the lists.
- **IntelliJ IDEA**, **VS Code** and **Sublime Text**: Mirada's viewing keys, with the editor's own
  for what an editor does too. They help when your hands already know one of them.

| Command | IntelliJ IDEA | VS Code | Sublime Text |
| --- | --- | --- | --- |
| Go to Image… | <kbd>Ctrl+Shift+N</kbd> (<kbd>⇧⌘O</kbd>), or <kbd>Ctrl+P</kbd> | <kbd>Ctrl+P</kbd> (<kbd>⌘P</kbd>) | <kbd>Ctrl+P</kbd> (<kbd>⌘P</kbd>) |
| Open Recent… | <kbd>Ctrl+E</kbd> (<kbd>⌘E</kbd>) | <kbd>Ctrl+R</kbd> (<kbd>⌃R</kbd>) | <kbd>Ctrl+Shift+O</kbd> (<kbd>⇧⌘O</kbd>) |
| Settings | <kbd>Ctrl+Alt+S</kbd> (<kbd>⌘,</kbd>) | <kbd>Ctrl+,</kbd> (<kbd>⌘,</kbd>) | <kbd>Ctrl+,</kbd> (<kbd>⌘,</kbd>) |
| Close Window | <kbd>Ctrl+F4</kbd> or <kbd>Ctrl+W</kbd> (<kbd>⌘W</kbd>) | <kbd>Ctrl+W</kbd> (<kbd>⌘W</kbd>) | <kbd>Ctrl+W</kbd> (<kbd>⌘W</kbd>) |
| Thumbnails, Image Properties | <kbd>Alt+1</kbd>, <kbd>Alt+7</kbd> (<kbd>⌘7</kbd>), and <kbd>T</kbd>, <kbd>I</kbd> | <kbd>T</kbd>, <kbd>I</kbd> | <kbd>T</kbd>, <kbd>I</kbd> |

In VS Code's keymap <kbd>Ctrl+R</kbd> opens a recent folder, so turning is <kbd>R</kbd> and
<kbd>Shift+R</kbd> alone. The palette opens with its own keys in every keymap (see
[Changing the palette's keys](#changing-the-palettes-keys)), which are VS Code's and Sublime Text's;
IntelliJ IDEA's <kbd>Ctrl+Shift+A</kbd> is one you can add there.

## The command palette

**<kbd>Ctrl+Shift+P</kbd>**, **<kbd>Alt+X</kbd>** (Emacs's <kbd>M-x</kbd>) or **<kbd>F1</kbd>**
opens it; <kbd>⇧⌘P</kbd>, <kbd>⌥X</kbd> or <kbd>F1</kbd> on a Mac. It lists every command by name,
with its key, and the highlighted one's description underneath. Type to narrow the list: letters
match in order, not necessarily together, so `kz` finds Keep Zoom When Stepping. A command that
cannot run right now, such as Next Image on the last image, is greyed, with the reason.

![The command palette over the window with "rot" typed: Rotate Left highlighted with its key Shift+R, then Rotate Right, the editor's rotate commands greyed, and the highlighted command's description underneath](/screenshots/docs/palette.jpg "The command palette, narrowed to "rot": each command with its key, the greyed ones with a reason.")

Inside the palette, its pickers, the Message Log and the Bookmarks and Notes list, the keys that
move follow your keymap (**Settings › Keys › Keymap**):

| Key | Mirada's keymap (and IntelliJ IDEA's, VS Code's and Sublime Text's) | Emacs's keymap |
| --- | --- | --- |
| Move the selection a row | <kbd>↑</kbd> <kbd>↓</kbd> | <kbd>C-p</kbd> <kbd>C-n</kbd>, and the arrows |
| Move by a page | <kbd>Page Up</kbd> <kbd>Page Down</kbd> | <kbd>M-v</kbd> <kbd>C-v</kbd>, and Page Up and Down |
| The first and the last row | <kbd>Ctrl+Home</kbd> <kbd>Ctrl+End</kbd> (<kbd>⌘</kbd> on a Mac) | <kbd>M-&lt;</kbd> <kbd>M-&gt;</kbd> |
| Run the selected command | <kbd>Enter</kbd> | <kbd>Enter</kbd> |
| Open the selected command's page | <kbd>Ctrl+H</kbd> | <kbd>Shift+F1</kbd> |
| Close | <kbd>Esc</kbd> | <kbd>Esc</kbd> or <kbd>C-g</kbd> |

The help key opens the command's row on the Keybindings page of your own version of Mirada (from
0.5.0), so its keys and its words are the ones you have. A keymap that takes all three of
<kbd>Ctrl+H</kbd>, <kbd>F1</kbd> and <kbd>Shift+F1</kbd> for commands leaves the palette without one.

Closing the palette or a picker puts the focus back where it was.

The text field takes Emacs's editing keys as well: <kbd>Ctrl+A</kbd> and <kbd>Ctrl+E</kbd> to the
ends, <kbd>Ctrl+F</kbd> and <kbd>Ctrl+B</kbd> a character, <kbd>Alt+F</kbd> and <kbd>Alt+B</kbd> a
word, <kbd>Ctrl+K</kbd> to cut to the end, and <kbd>Ctrl+Y</kbd> to paste. It is the same palette as [Editora](https://editora-project.dev)'s
and [Termina](https://termina-project.dev)'s, with the same matching.

### Go to Image and Open Recent

The palette also lists **images and folders**. **Go to Image…** (<kbd>Ctrl+P</kbd>) opens it over the
folder's file names, and **Open Recent…** (<kbd>Ctrl+Shift+O</kbd>) over the last ten folders. See
[The folder](/docs/the-folder).

## Changing the palette's keys

The keys that open the palette are yours to choose: **Settings → Keys → Command palette**. **Add a
key…**, then press it; pressing one that is already there takes it off; **Default** puts the three
back. A key you choose there wins over whatever it did before, so you can give the palette
<kbd>Space</kbd> or <kbd>P</kbd> if you would rather.

They are kept in `settings.json` as `palette.keys`, in Emacs-style tokens, which you can edit
by hand:

```json
"palette.keys" : "C-S-p M-x f1"
```

`C-` is <kbd>Ctrl</kbd>, `S-` <kbd>Shift</kbd>, `M-` <kbd>Alt</kbd> (<kbd>Option</kbd> on a Mac) and
`Cmd-` <kbd>⌘</kbd>. A key the palette uses to move its selection, such as <kbd>Ctrl+P</kbd>, stays
the palette's while it is open. A setting with no key Mirada can read is the default again, so a
bad edit never leaves the palette without a way in.

## Your own keys

Any command can be given keys of your own, and they win over the keymap's. **Settings → Keys →
Command keys** lists every command with its group and its keys; **Customize Keys…** in the palette
opens it. Type in the field over the list to find a command by name or by key (`rotate`, `Ctrl+R`).
Then, on a command's row:

- **Add a key…**, or <kbd>Enter</kbd> or <kbd>Space</kbd> on the row, waits for a key: press it, or
  <kbd>Esc</kbd> to cancel. The key joins the command's others.
- **No keys**, or <kbd>Delete</kbd> on the row, takes all of its keys away.
- **Default** puts the keymap's keys back.

A key another command already has (where both work: the editor's keys are apart from the viewer's)
is named under the list and in that command's row, and Mirada asks before it moves. **Reassign**
gives it to the new command, and the other one keeps the rest of its keys; **Cancel** leaves it
where it was. Default asks the same way when one of the keymap's keys has gone to another command
since. The palette's last key is never taken, so there is always a way in.

They are kept in `settings.json` as `keys.<command id>`, which you can also edit by hand; a blank
value (`""`) takes a command's keys away:

```json
"keys.go.next" : "n space",
"keys.tool.properties" : "C-i"
```

Each command's id, such as `go.next` or `editor.save`, is in Mirada's
[keymaps](https://github.com/adriandeleon/Mirada/tree/main/src/main/resources/com/mirada/keymaps).
The properties sidebar and the
thumbnail strip are `tool.properties` and `tool.thumbnails` (<kbd>I</kbd> and <kbd>T</kbd>, and
<kbd>M-1</kbd> and <kbd>M-2</kbd> in the Emacs keymap); keys you gave them under their old names,
`view.properties` and `view.thumbnails`, move to the new ones at the next start.
