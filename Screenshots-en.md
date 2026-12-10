# Screenshots

[Русский](Скриншоты) · **English** · [Özbekça](Screenshots-uz) · [Ўзбекча](Screenshots-uz-Cyrl) ·
[Home](Home-en)

![Region screenshot and the editor over the screen](https://raw.githubusercontent.com/xackera/Kadr/main/assets/demo/editor.gif)

## Four modes

| Mode | Default keys | What happens |
|---|---|---|
| A region of the screen | `PrtScr` | The screen freezes, you select a region, draw on top of it if you want, and save. |
| The active window | `Alt+PrtScr` | The window that currently has the focus is captured right away. |
| The active monitor | `Shift+PrtScr` | The monitor with the active window, or the monitor under the cursor, is captured right away — whichever is chosen in the settings. |
| All monitors | `Ctrl+PrtScr` | The whole desktop with every monitor is captured right away. |

The keys are changed in the settings — see [Hotkeys](Hotkeys-en). A region screenshot can also be started from
the tray: by a left click on the icon (the choice panel) or through the right-click menu → **Take a screenshot**.

## A region screenshot

1. Press `PrtScr`. The screen will freeze and dim.
2. Hold the left mouse button and select a region. Its size in pixels is shown next to the frame.
   To take the whole screen, simply click on it without dragging the mouse.
3. The frame can be adjusted:
   - drag any of the 8 handles on the corners and sides;
   - drag the whole frame by taking it in the middle;
   - the arrow keys move it by one pixel, `Shift` + the arrows resize it by one pixel;
   - `Ctrl+A` selects the whole monitor.
4. Draw what you need — see [Editor](Editor-en).
5. Press `Enter` or ✓ on the side panel.

The right mouse button cancels step by step: first it deselects the object, then it drops the selection, then it
closes the screenshot mode. `Esc` closes immediately, without saving.

### Several monitors

Every screen dims at once, and you can select on any of them. A whole screen is chosen by a click on it or by
`Ctrl+A` while the cursor is on the monitor you need. One region cannot cross the border between two monitors:
the frame always stays within a single screen. To capture all monitors as one picture, use `Ctrl+PrtScr`.

The amount of dimming around the region is adjustable: **Settings → Screenshots → Screen dimming around the
region** (0–90 %).

### The side action panel

| Button | Keys | Action |
|---|---|---|
| Aa | — | Recognise the text in the selected region and copy it to the clipboard. |
| Copy | `Ctrl+C`, `Ctrl+Insert` | Copy the picture to the clipboard. |
| Print | `Ctrl+P` | Print it on a printer. |
| Save | `Ctrl+S` | Save it to a file, choosing the name and the folder. |
| ✓ Done | `Enter` | Save or copy — as set in the settings. |
| ✕ Close | `Esc` | Close without saving. |

### Without the editor

If you clear the **Settings → Screenshots → Always activate the editor** checkbox, the shot is taken as soon as
you release the mouse button after selecting. To change this behaviour just once, hold `Ctrl` while starting the
screenshot from the tray.

## Where a screenshot is saved

With the "Done" button and `Enter` the screenshot is saved the way **Settings → Screenshots** says:

- **Save the screenshot to the computer** — into the chosen folder (the Desktop by default);
- **Copy the screenshot to the clipboard** — to paste it straight into a messenger or a document;
- both can be on at the same time.

The file name is set by a template, `Screenshot-{YYYY}{MM}{DD}-{hh}{mm}{ss}` by default. The substitutions:

| Substitution | Meaning |
|---|---|
| `{YYYY}` `{MM}` `{DD}` | Year, month, day |
| `{hh}` `{mm}` `{ss}` | Hours, minutes, seconds |
| `{w}` | The title of the window that was active |
| `{n}` `{nn}` `{nnn}` | A sequence number: 1, 01, 001 |

The format is PNG or JPEG (for JPEG the quality is selectable). **Open the file after saving** can be turned on —
the shot will open in whatever program Windows uses for pictures.

After saving, a notification appears; a click on it opens the folder with the file.

## Useful settings

- **Active monitor screenshot takes** — the monitor with the active window (the default) or the monitor under
  the mouse cursor.
- **Remember the selected region** — next time the frame will appear where it was.
- **Show the mouse cursor** — the cursor will get into the screenshot.
- **Play a sound** — the shutter sound; a `.wav` file of your own can be chosen.
- **Two mouse buttons at once for a screenshot** — press the left and the right button together to take a region
  screenshot (the "Hotkeys" tab).
