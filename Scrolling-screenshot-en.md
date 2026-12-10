# Scrolling screenshot

[Русский](Скриншот-с-прокруткой) · **English** · [Özbekça](Scrolling-screenshot-uz) ·
[Ўзбекча](Scrolling-screenshot-uz-Cyrl) · [Home](Home-en)

It captures what does not fit on the screen: a long web page, a conversation, a document, a table. Kadr scrolls
the content by the mouse wheel itself and stitches the frames into one long picture.

![Auto-scrolling and stitching the frames into one image](https://raw.githubusercontent.com/xackera/Kadr/main/assets/demo/scrolling.gif)

## How to do it

1. Start the mode: the tray menu → **Scrolling screenshot**, the button on the choice panel (a left click on the
   tray icon) or `Kadr.exe -c` from the command line. This mode has no hotkey of its own, but it can be put on a
   left click on the tray icon: **Settings → General → Action on a tray click**.
2. Select the region to be scrolled — for example the text of the page without the site header and the side
   menus. A click without dragging selects the whole screen. The minimum size of the region is 64×64 pixels.
3. Press **Start capture** or `Enter`.
4. Move the cursor inside the region and keep it there — the automatic scrolling will begin. The preview of the
   stitched picture grows next to the region. If you take the cursor out of the region, the scrolling pauses and
   a hint appears.
5. The capture stops by itself when the content stops scrolling (about one and a half seconds after the end of
   the page) or when the height of the picture reaches 32,768 pixels.
6. Choose an action on the panel:

| Button | Keys | Action |
|---|---|---|
| ✓ Done | `Enter` | Save or copy — as set in the screenshot settings. |
| Copy | `Ctrl+C` | Copy to the clipboard. |
| Save | `Ctrl+S` | Save to a file, choosing the name. |
| ✕ Close | `Esc` | Close without saving. |

Where the result is saved and under what name is the same as for ordinary screenshots, see
[Screenshots](Screenshots-en#where-a-screenshot-is-saved).

## Tips

- Select only the scrollable part. Pinned headers, floating buttons and banners that get into the region repeat
  on every frame and interfere with the stitching.
- During the capture Kadr scrolls by itself: your clicks and mouse wheel inside the region are blocked for a
  while so that the stitching is not disturbed by accident. The Kadr panel stays available.
- Animations, auto-playing video and advertisements loaded while scrolling can leave seams in the stitching. If
  that happens, try again with a narrower region.
