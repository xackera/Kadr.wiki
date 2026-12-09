# Installation and updating

[Русский](Установка) · **English** · [Özbekça](Installation-uz) · [Ўзбекча](Installation-uz-Cyrl) ·
[Home](Home-en)

## System requirements

**Screenshots and the editor**

- Windows 10 version 2004 (build 19041) or newer, or Windows 11, 64-bit.
- About 100 MB of memory, any processor; administrator rights are not needed for everyday use.
- For text recognition — a Windows language pack with the language you need (no internet required).

**Video recording**

- The same, plus a graphics card with Direct3D 11 support — any modern one will do, integrated included.
- For 1080p 60 fps and 4K a hardware H.264 encoder is needed (Intel Quick Sync, NVIDIA NVENC, AMD VCE/VCN).
  Without one these modes load the processor heavily; 720p and 1080p 30 fps work without it too.
- A microphone and a webcam — if you want them.

## Which installer to choose

All releases are on the [Releases](https://github.com/xackera/Kadr/releases) page.

| File | For which computers |
|---|---|
| `Kadr-<version>-x64.msi` | Ordinary computers and laptops on Intel and AMD — almost all of them. |
| `Kadr-<version>-arm64.msi` | Computers on ARM: Snapdragon, Surface Pro X / 11, Copilot+ PC. The build is experimental. |

The x64 version works on Windows 11 for ARM as well — through the built-in emulation, but the native build is
faster and kinder to the battery.

The .NET runtime is already inside the installer; there is nothing else to install.

## Installation

1. Download the MSI and run it.
2. If Windows shows the "Windows protected your PC" window, press **More info → Run anyway**. The installer is
   not signed with a developer certificate, which is why SmartScreen warns about it.
3. Accept the licence and choose the folder (`C:\Program Files\Kadr` by default).
4. On the "Additional tasks" page choose the **program language** — "Same as Windows" by default — and leave or
   clear the **Create a desktop shortcut** checkbox.
5. After the installation, leave the **Start Kadr** checkbox ticked — the program will appear in the tray.

A Start menu shortcut is always created. Administrator rights are needed for the installation.

The language of the setup window itself is chosen by the language of Windows: a Russian system gets Russian,
everything else gets English. The language of the program does not depend on it and can be changed later in the
settings, on the "General" tab.

Kadr works from the tray — the icon next to the clock. Started from the Start menu or by the shortcut, it opens
the settings window; with autostart on, it starts silently straight into the tray when you log in to Windows.

## Updating

Since version 1.3.0 Kadr updates itself — see [Updates](Updates-en).

Doing it by hand also works: just install the new version over the old one, there is no need to remove the
previous one. The installer closes the running program itself, replaces the files, and the settings are kept.

What changed in each version is in the
[CHANGELOG](https://github.com/xackera/Kadr/blob/main/CHANGELOG.md).

## Removal

**Windows Settings → Apps → Kadr → Uninstall** (or "Programs and Features" in the Control Panel).

The settings and the logs stay in the `%LocalAppData%\Kadr` folder after removal — in case you install it again.
If you do not need them, delete that folder by hand. Saved screenshots and videos are not touched by the program.
