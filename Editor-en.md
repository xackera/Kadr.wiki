# Editor

[Русский](Редактор) · **English** · [Özbekça](Editor-uz) · [Ўзбекча](Editor-uz-Cyrl) · [Home](Home-en)

The editor opens right on the frozen screen after a region has been selected (see
[Screenshots](Screenshots-en)). The toolbar appears under the frame and the action panel on the right.
Everything drawn gets into the screenshot; the panels do not.

## Tools

| Tool | Key | Particulars |
|---|---|---|
| Arrow | `A` | With `Shift` — strictly horizontal or vertical. |
| Line | `L` | With `Shift` — strictly horizontal or vertical. |
| Pencil | `P` | Freehand drawing. With `Shift` — a straight horizontal or vertical line. |
| Marker | `M` | A semi-transparent highlight, like a text marker. |
| Rectangle | `R` | A frame. With `Shift` — a square. |
| Filled rectangle | `F` | A solid rectangle of colour — to cover a fragment or to put a plate under text. With `Shift` — a square. |
| Oval | `O` | With `Shift` — a circle. |
| Text | `T` | Click where you need the text and type. |
| Numbered label | `N` | A circle with a number; every next label gets a number one higher. |
| Blur | `B` | Blurs a fragment of the shot — for passwords, faces, personal data. |
| Invert | `I` | Changes the colours of a fragment of the shot to their opposites. |

The keys can be reassigned: **Settings → Hotkeys → Screenshot editor** (see [Hotkeys](Hotkeys-en#the-screenshot-editor)).

Clicking the active tool on the panel again turns it off — then the mouse can move the region frame once more.

Blur and invert change only the shot itself and always lie under the other objects: arrows and text on top of
them stay as they are.

## Colour and thickness

- **Colour** — the button with the coloured circle: a palette of 9 colours and **Custom colour** for any other
  one. The custom colour you choose is added to the palette.
- **Line thickness** — the mouse wheel, the `+` and `-` keys (as well as `+` and `−` on the numeric keypad) or
  the slider on the panel, from 2 to 60 pixels.

If an object is selected, the new colour and thickness are applied to it. The thickness, the colour and the
palette are remembered until the next time.

**Shadows** for the objects are turned on and off in **Settings → Screenshots → Draw object shadows**.

## Working with objects

- Click a drawn object to select it: the handles will appear.
- Drag the object to move it; pull the handles to resize it.
- `Delete` or `Backspace` — remove the selected object.
- `Ctrl+Z` — undo, `Ctrl+Y` — redo. There is an undo button on the panel too.
- The right mouse button deselects an object or finishes entering text.

## What is on the panels

Unneeded buttons can be removed: **Settings → Screenshots → Editor panels**. There is a checkbox there for every
tool, for the thickness, the colour and undo (the toolbar), and for "Recognise text", "Copy", "Print", "Save"
(the action panel). "Done" and "Close" are always there. The **Show all buttons** button brings everything back.

A hidden command is switched off completely, not merely taken off the panel: its key stops working as well. For
example, with "Copy" hidden, `Ctrl+C` does nothing in the editor, and with the thickness hidden, neither the
mouse wheel nor `+`/`-` changes it. If the tool chosen as the default one is hidden, the editor opens with no
tool selected.

## The default tool

**Settings → Screenshots → Default editor element**:

- **Moving the frame** — after selecting, no tool is chosen and the mouse moves the frame;
- **Arrow** — arrows can be drawn right away;
- **Remember the last choice** — the tool used the previous time will be selected.

## Text recognition

The **Aa** button on the action panel recognises the text in the selected region and copies it to the clipboard.
The recognition engine built into Windows is used: it works without the internet, and the language is taken from
the languages of Windows. If the language you need is missing, add it in
**Windows Settings → Time & language → Language & region**.
