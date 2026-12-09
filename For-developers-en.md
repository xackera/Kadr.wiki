# For developers

[Русский](Для-разработчиков) · **English** · [Özbekça](For-developers-uz) ·
[Ўзбекча](For-developers-uz-Cyrl) · [Home](Home-en)

The source code: [github.com/xackera/Kadr](https://github.com/xackera/Kadr). The
[PolyForm Noncommercial 1.0.0](https://github.com/xackera/Kadr/blob/main/LICENSE) licence — it may be changed and
distributed for noncommercial purposes only, keeping the text of the licence.

## Technologies

- .NET 8, WPF, the target platform `net8.0-windows10.0.22621.0`, the minimum is Windows 10 19041.
- Screen capture: GDI for screenshots, Windows.Graphics.Capture + Direct3D 11 for video.
- Video encoding: MediaStreamSource + MediaTranscoder (Media Foundation), H.264 + AAC in MP4.
- Sound: WASAPI (NAudio), capture of the microphone and the system sound.
- Text recognition: Windows.Media.Ocr.
- Translations: satellite assemblies from `.resx`, the `tools/i18n/strings.json` dictionary and the `make-resx.py`
  generator.
- Libraries: CommunityToolkit.Mvvm, H.NotifyIcon, Microsoft.Extensions.Hosting, NLog, NAudio, Vortice.Windows.
  The list with the licences is in
  [THIRD-PARTY-NOTICES.md](https://github.com/xackera/Kadr/blob/main/THIRD-PARTY-NOTICES.md).

## Layout

| Project | Purpose |
|---|---|
| `src/Kadr.Common` | Settings, hotkeys, file name templates, the IPC protocol. |
| `src/Kadr.Capture` | Monitors, DPI, screen capture through GDI. |
| `src/Kadr.Recording` | The recording library: WGC + Direct3D, WASAPI, encoding, cursor highlighting. |
| `src/Kadr.Recorder` | The separate video recording process `Kadr.Recorder.exe`, driven over a named pipe. |
| `src/Kadr.App` | The WPF application: tray, hotkeys, the overlay and the editor, scrolling, recording, settings. |
| `installer` | The MSI installer built with WiX; `embed-languages` puts the language transforms into it. |
| `tools/i18n` | The translation dictionary, the `.resx` generator, the checks and window snapshots taken without a screen. |
| `tests` | Automated test scripts. |

## Building

The .NET 8 SDK is needed.

```bash
dotnet build Kadr.sln -c Release
```

Run `src\Kadr.App\bin\Release\net8.0-windows10.0.22621.0\Kadr.exe` (the .NET 8 Desktop Runtime is needed).

## Installer

WiX 5 is needed:

```bash
dotnet tool install --global wix --version 5.0.2
wix extension add -g WixToolset.UI.wixext/5.0.2
wix extension add -g WixToolset.Util.wixext/5.0.2
```

Building the self-contained publication and the MSI:

```bash
powershell -ExecutionPolicy Bypass -File installer\build.ps1 -Version 1.4.1
powershell -ExecutionPolicy Bypass -File installer\build.ps1 -Version 1.4.1 -Arch arm64
```

The result is `dist\Kadr-<version>-x64.msi` and `dist\Kadr-<version>-arm64.msi`, with a `.sha256` next to each
one for checking by hand. The ARM64 build is cross-compiled on an ordinary x64 computer. The version from
`-Version` is written both into the MSI and into `Kadr.exe`.

There is one MSI for every language: the package is built in each language, English is the base one, and the
others are put into it as language transforms. Windows Installer chooses the language of the setup window itself,
by the language of the system; a system it does not know gets the base one. To force it —
`msiexec /i Kadr-1.4.1-x64.msi TRANSFORMS=":1049"`.

## Making a release

The automatic update reads the latest release through the GitHub API, so a release must have:

- the tag `vX.Y.Z` matching the version of the build;
- both installers named exactly as they come out of the build: `Kadr-X.Y.Z-x64.msi` and `Kadr-X.Y.Z-arm64.msi`.
  The program takes the checksum from the GitHub response (the `digest` field of a release file); attaching
  `.sha256` files is optional — they are used only if GitHub did not give the checksum;
- the "Latest" mark, with no "pre-release" and not a draft — the program does not see drafts and pre-releases.

Users see the text of the release in the update window as the list of changes.

For testing without publishing there is a hidden `update_source_url` setting in `settings.json`: an address or a
path to a JSON in the format of the GitHub response (`tag_name`, `body`, `assets[].name`,
`assets[].browser_download_url`, `assets[].size`, `assets[].digest`); the file paths in it may be local.

## Tests

`tests/` holds PowerShell scripts that drive the program with the mouse and the keyboard:

- `test-i18n.ps1` — translations: how complete the dictionary is, strings forgotten in the code, satellites in
  the build; it touches neither the mouse nor the keyboard;
- `test-record.ps1` — a 5-second recording through `Kadr.Recorder --test`, without the application (`-Mic`,
  `-Sys`, `-Highlight`);
- `test-video.ps1`, `test-scroll.ps1`, `test-pause.ps1`, `test-more.ps1` — scenarios through the application;
- `grab-frame.ps1` — pull a frame out of an MP4 into a PNG.

While the scripts are running, do not touch the mouse and the keyboard.

## Changes

The version history is in [CHANGELOG.md](https://github.com/xackera/Kadr/blob/main/CHANGELOG.md).
