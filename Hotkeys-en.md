# Hotkeys

[Русский](Горячие-клавиши) · **English** · [Özbekça](Hotkeys-uz) · [Ўзбекча](Hotkeys-uz-Cyrl) · [Home](Home-en)

Every combination is set in **Settings → Hotkeys**. To assign one: click the field and press the combination you
need; `Esc` cancels the input, and the cross on the right clears it.

## Global

They work in any program while Kadr is running.

| Action | Default |
|---|---|
| Screenshot of a region of the screen | `PrtScr` |
| Screenshot of the active window | `Alt+PrtScr` |
| Screenshot of the active monitor | `Shift+PrtScr` |
| Screenshot of the desktop (all monitors) | `Ctrl+PrtScr` |
| Record / stop video | `Ctrl+Shift+PrtScr` |
| Pause video | `Shift+Pause` |

Without modifiers only special keys can be assigned: `PrtScr`, `Pause`, `ScrollLock`, `Insert`, `Home`, `End`,
`PageUp`, `PageDown`, `F1`–`F24` and some keys of the numeric keypad. Ordinary letters and digits work only
together with `Ctrl`, `Alt`, `Shift` or `Win`.

The same combination cannot be assigned to two actions — Kadr warns you and keeps the previous one.

### PrtScr is taken by Snipping Tool or another screenshot program

Kadr intercepts its own combinations before other programs, so `PrtScr` works even if Windows has given it to
Snipping Tool or another screenshot program uses it. If the PrtScr key is assigned to opening Snipping Tool in
the Windows settings, a **Turn off the PrtScr interception** button appears on the tab — it switches that Windows
setting off.

### Mouse buttons

- **Two mouse buttons at once for a screenshot** — press the left and the right one together to capture a region.
- **Ctrl + Shift + two mouse buttons at once for video** — start and stop the recording.

In silent mode the mouse-button shortcut is off.

## The screenshot editor

These work while the [editor](Editor-en) is open. Modifiers are not required — a single key is enough.

| Command | Default |
|---|---|
| Arrow | `A` |
| Line | `L` |
| Pencil | `P` |
| Marker | `M` |
| Rectangle | `R` |
| Filled rectangle | `F` |
| Oval | `O` |
| Text | `T` |
| Numbered label | `N` |
| Blur | `B` |
| Invert | `I` |
| Increase the line thickness | `+` |
| Decrease the line thickness | `-` |

The `+` and `−` keys on the numeric keypad always change the thickness, whatever the settings. The **Restore the
default editor keys** button resets every assignment of this section.

The keys of tools hidden in the editor panel settings do not work; they are shown in grey in the list.

You cannot assign:

- the editor's built-in keys (see below);
- a key that is already assigned to another editor command;
- a combination taken by a global hotkey.

### The editor's built-in keys

They cannot be reassigned. Copying, saving, printing and undo do not work by their keys either if their buttons
are hidden in the editor panel settings.

| Action | Keys |
|---|---|
| Done: save or copy according to the settings | `Enter` |
| Close without saving | `Esc` |
| Copy to the clipboard | `Ctrl+C`, `Ctrl+Insert` |
| Save to a file | `Ctrl+S` |
| Print | `Ctrl+P` |
| Undo / redo | `Ctrl+Z` / `Ctrl+Y` |
| Select the whole monitor | `Ctrl+A` |
| Delete the selected object | `Delete`, `Backspace` |
| Move the region by one pixel | the arrows |
| Resize the region by one pixel | `Shift` + the arrows |
| Line thickness | the mouse wheel |

## Video recording and the scrolling screenshot

On the panels of these modes: `Enter` starts (or "Done" after a scrolling capture), `Esc` cancels or closes,
`Ctrl+C` and `Ctrl+S` copy and save the result of the scrolling.
