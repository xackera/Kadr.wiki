# Işlab çiquvçilar uçun

[Русский](Для-разработчиков) · [English](For-developers-en) · **Özbekça** ·
[Ўзбекча](For-developers-uz-Cyrl) · [Boş sahifa](Home-uz)

Manba kodi: [github.com/xackera/Kadr](https://github.com/xackera/Kadr). Litsenziya —
[PolyForm Noncommercial 1.0.0](https://github.com/xackera/Kadr/blob/main/LICENSE): özgartiriş va tarqatiş faqat
notijorat maqsadlarda, litsenziya matnini saqlab mumkin.

## Texnologiyalar

- .NET 8, WPF, moljal platforma `net8.0-windows10.0.22621.0`, eng kami Windows 10 19041.
- Ekrandan oliş: skrinşotlar uçun GDI, video uçun Windows.Graphics.Capture + Direct3D 11.
- Videoni koderlaş: MediaStreamSource + MediaTranscoder (Media Foundation), MP4 da H.264 + AAC.
- Tovuş: WASAPI (NAudio), mikrofon va tizim tovuşini oliş.
- Matnni tanib oliş: Windows.Media.Ocr.
- Tarjimalar: `.resx` dan satellit yiğmalar, `tools/i18n/strings.json` luğati va `make-resx.py` generatori.
- Kutubxonalar: CommunityToolkit.Mvvm, H.NotifyIcon, Microsoft.Extensions.Hosting, NLog, NAudio,
  Vortice.Windows. Litsenziyalari bilan röyxat —
  [THIRD-PARTY-NOTICES.md](https://github.com/xackera/Kadr/blob/main/THIRD-PARTY-NOTICES.md) da.

## Tuziliş

| Loyiha | Vazifasi |
|---|---|
| `src/Kadr.Common` | Sozlamalar, tezkor tugmalar, fayl nomi şablonlari, IPC bayoni. |
| `src/Kadr.Capture` | Monitorlar, DPI, GDI orqali ekrandan oliş. |
| `src/Kadr.Recording` | Yoziş kutubxonasi: WGC + Direct3D, WASAPI, koderlaş, körsatkiçni yoritiş. |
| `src/Kadr.Recorder` | Alohida video yoziş jarayoni `Kadr.Recorder.exe`, named pipe orqali boşqariladi. |
| `src/Kadr.App` | WPF dasturi: trey, tezkor tugmalar, ekran ustidagi qatlam va muharrir, aylantiriş, yoziş, sozlamalar. |
| `installer` | WiX dagi MSI örnatuvçi; `embed-languages` unga til transformalarini joylaştiradi. |
| `tools/i18n` | Tarjimalar luğati, `.resx` generatori, tekşirişlar va ekransiz oyna suratlari. |
| `tests` | Avtomatik tekşiriş skriptlari. |

## Yiğiş

.NET 8 SDK kerak.

```bash
dotnet build Kadr.sln -c Release
```

Işga tuşiriş: `src\Kadr.App\bin\Release\net8.0-windows10.0.22621.0\Kadr.exe` (.NET 8 Desktop Runtime kerak).

## Örnatuvçi

WiX 5 kerak:

```bash
dotnet tool install --global wix --version 5.0.2
wix extension add -g WixToolset.UI.wixext/5.0.2
wix extension add -g WixToolset.Util.wixext/5.0.2
```

Özi yetarli nusxa va MSI ni yiğiş:

```bash
powershell -ExecutionPolicy Bypass -File installer\build.ps1 -Version 1.4.0
powershell -ExecutionPolicy Bypass -File installer\build.ps1 -Version 1.4.0 -Arch arm64
```

Natija — `dist\Kadr-<versiya>-x64.msi` va `dist\Kadr-<versiya>-arm64.msi`, har birining yonida qölda tekşiriş
uçun `.sha256`. ARM64 yiğmasi oddiy x64 kompyuterda kross-kompilyatsiya qilinadi. `-Version` dagi versiya MSI ga
ham, `Kadr.exe` ga ham yoziladi.

MSI hamma tillar uçun bitta: paket har bir tilda yiğiladi, asos ingliz tili, qolganlari esa unga til
transformalari bölib joylaştiriladi. Örnatiş oynasining tilini Windows Installer özi tizim tiliga köra tanlaydi;
tanimagan tizimga asos tegadi. Majburan — `msiexec /i Kadr-1.4.0-x64.msi TRANSFORMS=":1049"`.

## Reliz çiqariş

Avtomatik yangilaniş oxirgi relizni GitHub API orqali öqiydi, şuning uçun relizda böliş kerak:

- yiğma versiyasiga töğri keladigan `vX.Y.Z` tegi;
- ikkala örnatuvçi — nomi yiğmadan çiqqaniça: `Kadr-X.Y.Z-x64.msi` va `Kadr-X.Y.Z-arm64.msi`. Nazorat summasini
  dastur GitHub javobidan oladi (reliz faylining `digest` maydoni); `.sha256` fayllarini ilaş şart emas — ular
  faqat GitHub summani bermaganda işlatiladi;
- «Latest» belgisi, «pre-release» siz va qoralama bölmasin — qoralama va pre-relizlarni dastur körmaydi.

Reliz matnini foydalanuvçilar yangilaniş oynasida özgarişlar röyxati sifatida köradi.

Çiqarmasdan tekşiriş uçun `settings.json` da yaşirin `update_source_url` sozlamasi bor: GitHub javobi formatidagi
JSON ga manzil yoki yöl (`tag_name`, `body`, `assets[].name`, `assets[].browser_download_url`, `assets[].size`,
`assets[].digest`); undagi fayl yöllari mahalliy böliş mumkin.

## Tekşirişlar

`tests/` da dasturni siçqon va klaviatura bilan boşqaradigan PowerShell skriptlari yotadi:

- `test-i18n.ps1` — tarjimalar: luğatning tölaligi, kodda qolib ketgan satrlar, yiğmadagi satellitlar; siçqonga
  ham, klaviaturaga ham tegmaydi;
- `test-record.ps1` — dastursiz `Kadr.Recorder --test` orqali 5 sekundlik yoziş (`-Mic`, `-Sys`, `-Highlight`);
- `test-video.ps1`, `test-scroll.ps1`, `test-pause.ps1`, `test-more.ps1` — dastur orqali senariylar;
- `grab-frame.ps1` — MP4 dan kadrni PNG ga çiqariş.

Skriptlar işlab turganda siçqon va klaviaturaga tegmang.

## Özgarişlar

Versiyalar tarixi — [CHANGELOG.md](https://github.com/xackera/Kadr/blob/main/CHANGELOG.md) da.
