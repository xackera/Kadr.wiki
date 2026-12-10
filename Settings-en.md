# Settings

[Русский](Настройки) · **English** · [Özbekça](Settings-uz) · [Ўзбекча](Settings-uz-Cyrl) · [Home](Home-en)

The settings window: the tray menu → **Settings**, or starting Kadr from the Start menu. Changes are applied and
saved at once; there is no "Save" button.

![The interface language changes without a restart](https://raw.githubusercontent.com/xackera/Kadr/main/assets/demo/language.gif)

## General

- **Interface language** — Russian, English, Uzbek in the new Latin script (the 2026 alphabet) or Uzbek in
  Cyrillic. The default is "Same as Windows": the language is taken from the system, and if the system language
  is not supported, English is used. It changes at once, without a restart, and applies to everything: the
  windows, the tray menu and the notifications. The language can also be chosen during the installation, on the
  "Additional tasks" page.
- **Start the program when Windows starts** — Kadr starts silently, straight into the tray.
- **Silent mode** — no sounds, no notifications about successful actions, no progress windows and no
  mouse-button shortcut. It is also switched from the tray menu.
- **Action on a tray click** — what a left click on the icon does: the choice panel (screenshot, video,
  scrolling), a region screenshot, a video recording or a scrolling screenshot.
- **Updates**: the "Check for updates once a day" checkbox (off by default) and the "Check now" button, see
  [Updates](Updates-en).

## Hotkeys

The global combinations, the editor keys and the mouse-button shortcut — in detail on the
[Hotkeys](Hotkeys-en) page.

## Screenshots

- **Where to save**: to the computer, to the clipboard or to both; the folder and the file name template.
- **Format**: PNG or JPEG with a quality choice (50–100).
- **Editor**: always activate the editor, draw object shadows, the default tool, the dimming of the screen
  around the region (0–90 %).
- **Editor panels**: which buttons there are on the toolbar and on the action panel (see
  [Editor](Editor-en#what-is-on-the-panels)).
- **Other**: which monitor "Active monitor screenshot" captures (the one with the active window or the one under
  the cursor), show the mouse cursor, remember the selected region, the shutter sound (the built-in one or your
  own `.wav`), open the file after saving.

More in [Screenshots](Screenshots-en) and [Editor](Editor-en).

## Video

The folder and the name template, the quality, the maximum duration, the microphone, the system sound, the
webcam, the cursor and the click highlight, the control panel during the recording, the start and stop sounds,
starting the recording right after the region is selected. More in [Video recording](Video-recording-en).

## About

The version, the path to the settings file, the **Open the log folder** and **Open the data folder** buttons, the
licence.

## Where the data is kept

| What | Where |
|---|---|
| Settings | `%LocalAppData%\Kadr\settings.json` |
| Logs | `%LocalAppData%\Kadr\log\main-<date>.log` (the program) and `video-<date>.log` (the video recording) |

`settings.json` is an ordinary text file. It can be moved to another computer or deleted to bring back all the
default settings (close Kadr first: the tray menu → **Exit**).

### Portable mode

If an empty file named `portable` (with no extension) lies next to `Kadr.exe`, or the program is started with the
`--portable` switch, the settings and the logs are kept in the `data` folder next to the program instead of
`%LocalAppData%`. The mode is meant for a copy of the program on a flash drive or in a folder of your own; with
an ordinary installation into `Program Files` it is not needed.

## Command line

If Kadr is already running, the command is passed to the running copy; if not, the program starts and carries it
out.

| Switch | Action |
|---|---|
| `-r`, `--region` | A region screenshot |
| `-w`, `--window` | A screenshot of the active window |
| `-m`, `--monitor` | A screenshot of the active monitor |
| `-d`, `--desktop` | A screenshot of all monitors |
| `-v`, `--video` | Start or stop a video recording |
| `-c`, `--scroll` | A scrolling screenshot |
| `-u`, `--exit` | Close the running Kadr |
| `-s`, `--silent` | Start without the settings window, straight into the tray |
| `--portable` | Portable mode (see above) |

An example: `"C:\Program Files\Kadr\Kadr.exe" -r` — handy to put on a mouse button or a keyboard macro.
