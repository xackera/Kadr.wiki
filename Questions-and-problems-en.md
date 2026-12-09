# Questions and problems

[Русский](Вопросы-и-проблемы) · **English** · [Özbekça](Questions-and-problems-uz) ·
[Ўзбекча](Questions-and-problems-uz-Cyrl) · [Home](Home-en)

## While installing, Windows says "Windows protected your PC"

The installer is not signed with a paid developer certificate, so the SmartScreen filter does not know it. Press
**More info → Run anyway**. Download Kadr only from the [Releases](https://github.com/xackera/Kadr/releases) page
of this repository.

## PrtScr opens Snipping Tool or another screenshot program

Check that Kadr is running — its icon should be in the tray. Kadr intercepts its own combinations before other
programs. If PrtScr is assigned to Snipping Tool in the Windows settings, there will be a **Turn off the PrtScr
interception** button in **Settings → Hotkeys** — press it. If another screenshot program is set on the same key,
it is better to turn that program off or to reassign the key in it.

## A hotkey does not work

- Make sure the combination is set in **Settings → Hotkeys** and the field is not empty.
- Some programs running as administrator do not let keys through to ordinary programs. If the combination fails
  only in one such program, that is a Windows restriction.

## There is no sound when taking a screenshot

- Is the **Settings → Screenshots → Play a sound** checkbox on?
- Is **silent mode** on (the tray menu)? Sounds are off in it.
- Press **Listen** next to "Shutter sound". If there is silence, check the volume of the Windows system sounds
  and the chosen output device. If a file of your own is selected, press **Reset** to bring the built-in sound
  back.

## Text recognition does not work or confuses letters

Kadr uses the Windows recognition engine, which works with the languages installed in the system. Add the
language you need in **Windows Settings → Time & language → Language & region**. Clear text on a plain background
is recognised best; magnify small text on the screen before the screenshot.

## The video recording does not start

- **"Access to the microphone is denied"** — click the notification and allow apps to use the microphone in the
  Windows settings. Or choose "No microphone" in **Settings → Video**.
- **"Out of space"** — the drive with the folder for videos has less than 100 MB. Free some space or choose
  another folder.
- **"Screen capture is not supported"** — Windows is older than version 2004. Update Windows.

## The video stutters

Choose a lower quality in **Settings → Video → Recording quality**. The 1080p 60 fps and 4K modes load the
processor heavily without a hardware encoder on the graphics card. Make the recorded region smaller — that
reduces the load too.

## The scrolling screenshot was stitched with mistakes

Select only the scrollable part of the page, without pinned headers and floating buttons, and keep the cursor
inside the region. More in [Scrolling screenshot](Scrolling-screenshot-en#tips).

## The update does not install

- **"The checksum does not match"** — the file was damaged while downloading. Try again; if it repeats, download
  the installer from the [Releases](https://github.com/xackera/Kadr/releases) page and install it by hand.
- **"The update has been cancelled"** — "No" was pressed in the Windows window asking for administrator rights.
  Check for updates again and confirm.
- **"The update has not been installed"** — click the notification, and the installation log will open; attach it
  to an issue.
- **"GitHub has temporarily limited the requests"** — GitHub allows no more than 60 requests an hour from one
  address; wait and check later.
- **There is no "Install" button, only "Open the release page"** — the copy of Kadr is portable or built from the
  sources, and such copies do not update themselves.

## How to report a bug

Create an issue on the [Issues](https://github.com/xackera/Kadr/issues) page and attach:

- the Kadr version (**Settings → About**) and the Windows version;
- what you were doing and what went wrong;
- the log for that day: **Settings → About → Open the log folder**, the `main-<date>.log` file, and, if the
  problem is with video, `video-<date>.log` as well.

The logs hold no contents of screenshots, but they do hold folder paths with the Windows user name in them —
replace those before sending if you wish.
