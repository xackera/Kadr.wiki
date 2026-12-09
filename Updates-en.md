# Updates

[Русский](Обновления) · **English** · [Özbekça](Updates-uz) · [Ўзбекча](Updates-uz-Cyrl) · [Home](Home-en)

Since version 1.3.0 Kadr can find and install new versions by itself. The source is the
[Releases](https://github.com/xackera/Kadr/releases) page of this repository; the program has no server of its own.

## How to check

- **By hand** — the tray menu → **Check for updates** or **Settings → General → Check now**.
- **Automatically** — tick **Settings → General → Check for updates once a day**. Kadr then checks a minute after
  it starts and once a day after that. The checkbox is off by default: without it the program does not go online.

While checking, Kadr makes one request to GitHub; apart from the IP address and the Kadr version number, no data
is sent.

## When a new version is found

A notification "A new version of Kadr is available" appears, and the tray menu gets an **Install version X.Y.Z**
item. In silent mode there is no notification, but the menu item stays.

The update window shows the installed and the new version with the list of changes. The buttons:

- **Install** — download and install;
- **Later** — close the window; the version will be offered again at the next check;
- **Skip this version** — the automatic check stops offering it; a check by hand will still show it.

## How the installation goes

1. Kadr downloads the installer for its own computer (x64 or ARM64) and verifies its checksum. If the file is
   damaged or does not match, the installation does not start.
2. Kadr closes and the installer starts with a progress bar. Windows will ask to confirm administrator rights —
   the program lives in Program Files.
3. After the installation Kadr starts again and reports the result: "Kadr has been updated to version X.Y.Z",
   "The update has been cancelled" (if you decline in the rights window) or "The update has not been installed"
   with a link to the installation log.

The update goes into the same folder as the previous version and does not bring back a desktop shortcut if you
did not have one. The settings are kept.

An update will not start while a video is being recorded — finish the recording first.

## When it cannot be done automatically

- **Versions before 1.3.0** cannot update themselves: you have to update to 1.3.0 by hand once, downloading the
  installer from the release page. After that Kadr can update itself.
- **A portable copy** and a program built from the sources do not update themselves — instead of installing, the
  window offers to open the release page.
