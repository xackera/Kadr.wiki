# Ишлаб чиқувчилар учун

[Русский](Для-разработчиков) · [English](For-developers-en) · [Özbekça](For-developers-uz) · **Ўзбекча** ·
[Бош саҳифа](Home-uz-Cyrl)

Манба коди: [github.com/xackera/Kadr](https://github.com/xackera/Kadr). Лицензия —
[PolyForm Noncommercial 1.0.0](https://github.com/xackera/Kadr/blob/main/LICENSE): ўзгартириш ва тарқатиш фақат
нотижорат мақсадларда, лицензия матнини сақлаб мумкин.

## Технологиялар

- .NET 8, WPF, мўлжал платформа `net8.0-windows10.0.22621.0`, энг ками Windows 10 19041.
- Экрандан олиш: скриншотлар учун GDI, видео учун Windows.Graphics.Capture + Direct3D 11.
- Видеони кодерлаш: MediaStreamSource + MediaTranscoder (Media Foundation), MP4 да H.264 + AAC.
- Товуш: WASAPI (NAudio), микрофон ва тизим товушини олиш.
- Матнни таниб олиш: Windows.Media.Ocr.
- Таржималар: `.resx` дан саттелит йиғмалар, `tools/i18n/strings.json` луғати ва `make-resx.py` генератори.
- Кутубхоналар: CommunityToolkit.Mvvm, H.NotifyIcon, Microsoft.Extensions.Hosting, NLog, NAudio,
  Vortice.Windows. Лицензиялари билан рўйхат —
  [THIRD-PARTY-NOTICES.md](https://github.com/xackera/Kadr/blob/main/THIRD-PARTY-NOTICES.md) да.

## Тузилиш

| Лойиҳа | Вазифаси |
|---|---|
| `src/Kadr.Common` | Созламалар, тезкор тугмалар, файл номи шаблонлари, IPC баёни. |
| `src/Kadr.Capture` | Мониторлар, DPI, GDI орқали экрандан олиш. |
| `src/Kadr.Recording` | Ёзиш кутубхонаси: WGC + Direct3D, WASAPI, кодерлаш, кўрсаткични ёритиш. |
| `src/Kadr.Recorder` | Алоҳида видео ёзиш жараёни `Kadr.Recorder.exe`, named pipe орқали бошқарилади. |
| `src/Kadr.App` | WPF дастури: трей, тезкор тугмалар, экран устидаги қатлам ва муҳаррир, айлантириш, ёзиш, созламалар. |
| `installer` | WiX даги MSI ўрнатувчи; `embed-languages` унга тил трансформаларини жойлаштиради. |
| `tools/i18n` | Таржималар луғати, `.resx` генератори, текширишлар ва экрансиз ойна суратлари. |
| `tests` | Автоматик текшириш скриптлари. |

## Йиғиш

.NET 8 SDK керак.

```bash
dotnet build Kadr.sln -c Release
```

Ишга тушириш: `src\Kadr.App\bin\Release\net8.0-windows10.0.22621.0\Kadr.exe` (.NET 8 Desktop Runtime керак).

## Ўрнатувчи

WiX 5 керак:

```bash
dotnet tool install --global wix --version 5.0.2
wix extension add -g WixToolset.UI.wixext/5.0.2
wix extension add -g WixToolset.Util.wixext/5.0.2
```

Ўзи етарли нусха ва MSI ни йиғиш:

```bash
powershell -ExecutionPolicy Bypass -File installer\build.ps1 -Version 1.4.1
powershell -ExecutionPolicy Bypass -File installer\build.ps1 -Version 1.4.1 -Arch arm64
```

Натижа — `dist\Kadr-<версия>-x64.msi` ва `dist\Kadr-<версия>-arm64.msi`, ҳар бирининг ёнида қўлда текшириш учун
`.sha256`. ARM64 йиғмаси оддий x64 компьютерда кросс-компиляция қилинади. `-Version` даги версия MSI га ҳам,
`Kadr.exe` га ҳам ёзилади.

MSI ҳамма тиллар учун битта: пакет ҳар бир тилда йиғилади, асос инглиз тили, қолганлари эса унга тил
трансформалари бўлиб жойлаштирилади. Ўрнатиш ойнасининг тилини Windows Installer ўзи тизим тилига кўра танлайди;
танимаган тизимга асос тегади. Мажбуран — `msiexec /i Kadr-1.4.1-x64.msi TRANSFORMS=":1049"`.

## Релиз чиқариш

Автоматик янгиланиш охирги релизни GitHub API орқали ўқийди, шунинг учун релизда бўлиши керак:

- йиғма версиясига тўғри келадиган `vX.Y.Z` теги;
- иккала ўрнатувчи — номи йиғмадан чиққанича: `Kadr-X.Y.Z-x64.msi` ва `Kadr-X.Y.Z-arm64.msi`. Назорат суммасини
  дастур GitHub жавобидан олади (релиз файлининг `digest` майдони); `.sha256` файлларини илаш шарт эмас — улар
  фақат GitHub суммани бермаганда ишлатилади;
- «Latest» белгиси, «pre-release» сиз ва қоралама бўлмасин — қоралама ва пре-релизларни дастур кўрмайди.

Релиз матнини фойдаланувчилар янгиланиш ойнасида ўзгаришлар рўйхати сифатида кўради.

Чиқармасдан текшириш учун `settings.json` да яширин `update_source_url` созламаси бор: GitHub жавоби форматидаги
JSON га манзил ёки йўл (`tag_name`, `body`, `assets[].name`, `assets[].browser_download_url`, `assets[].size`,
`assets[].digest`); ундаги файл йўллари маҳаллий бўлиши мумкин.

## Текширишлар

`tests/` да дастурни сичқон ва клавиатура билан бошқарадиган PowerShell скриптлари ётади:

- `test-i18n.ps1` — таржималар: луғатнинг тўлалиги, кодда қолиб кетган сатрлар, йиғмадаги саттелитлар; сичқонга
  ҳам, клавиатурага ҳам тегмайди;
- `test-record.ps1` — дастурсиз `Kadr.Recorder --test` орқали 5 секундлик ёзиш (`-Mic`, `-Sys`, `-Highlight`);
- `test-video.ps1`, `test-scroll.ps1`, `test-pause.ps1`, `test-more.ps1` — дастур орқали сценарийлар;
- `grab-frame.ps1` — MP4 дан кадрни PNG га чиқариш.

Скриптлар ишлаб турганда сичқон ва клавиатурага тегманг.

## Ўзгаришлар

Версиялар тарихи — [CHANGELOG.md](https://github.com/xackera/Kadr/blob/main/CHANGELOG.md) да.
