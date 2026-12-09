# Örnatiş va yangilaş

[Русский](Установка) · [English](Installation-en) · **Özbekça** · [Ўзбекча](Installation-uz-Cyrl) ·
[Boş sahifa](Home-uz)

## Tizim talablari

**Skrinşotlar va muharrir**

- Windows 10 2004-versiyasi (19041-yiğma) va yangiroq yoki Windows 11, 64 bit.
- Taxminan 100 MB xotira, har qanday protsessor; kundalik iş uçun administrator huquqlari kerak emas.
- Matnni tanib oliş uçun — kerakli til bilan Windows til paketi (internet kerak emas).

**Video yoziş**

- Yuqoridagilar va Direct3D 11 ni qöllab-quvvatlaydigan videokarta — har qanday zamonaviy, iç videokartalar
  ham böladi.
- 1080p 60 k/s va 4K uçun apparat H.264 koderi kerak (Intel Quick Sync, NVIDIA NVENC, AMD VCE/VCN). U bölmasa
  bu rejimlar protsessorni qattiq band qiladi; 720p va 1080p 30 k/s usiz ham işlaydi.
- Mikrofon va veb-kamera — xohişga köra.

## Qaysi örnatuvçini tanlaş

Hamma relizlar [Releases](https://github.com/xackera/Kadr/releases) sahifasida.

| Fayl | Qanday kompyuterlar uçun |
|---|---|
| `Kadr-<versiya>-x64.msi` | Intel va AMD'li oddiy kompyuterlar va noutbuklar — deyarli hammasi. |
| `Kadr-<versiya>-arm64.msi` | ARM'li kompyuterlar: Snapdragon, Surface Pro X / 11, Copilot+ PC. Yiğma tajriba tartibida. |

ARM uçun Windows 11 da x64 versiyasi ham işlaydi — iç emulyatsiya orqali, ammo nativ yiğma tezroq va
batareyani tejaydi.

.NET muhiti örnatuvçining içida, qöşimça hiç nima örnatiş kerak emas.

## Örnatiş

1. MSI ni yuklab oling va işga tuşiring.
2. Windows «Windows kompyuteringizni himoya qildi» oynasini körsatsa — **Batafsil → Baribir işga tuşiriş** ni
   bosing. Örnatuvçi işlab çiquvçi sertifikati bilan imzolanmagan, şuning uçun SmartScreen ogohlantiradi.
3. Litsenziyani qabul qiling, papkani tanlang (odatda `C:\Program Files\Kadr`).
4. «Qöşimça vazifalar» varağida **dastur tilini** tanlang — odatda «Windows'da qanday bölsa» — va **Iş stolida
   yorliq yaratiş** belgisini qoldiring yoki oling.
5. Örnatişdan söng **Kadr ni işga tuşiriş** belgisini qoldiring — dastur treyda paydo böladi.

«Start» menyusidagi yorliq har doim yaratiladi. Örnatiş uçun administrator huquqlari kerak böladi.

Örnatiş oynasining özining tili Windows tiliga köra tanlanadi: rus tizimida rus tili, qolganlarida ingliz
tili. Dasturning tili bunga boğliq emas, uni keyin sozlamalarda, «Umumiy» varağida özgartiriş mumkin.

Kadr treydan işlaydi — belgiça soat yonida. «Start» menyusidan yoki yorliq bilan işga tuşirilganda sozlamalar
oynasi oçiladi; avtomatik işga tuşiş yoqilgan bölsa, Windows'ga kirganda dastur jim, töğridan töğri treyga
tuşadi.

## Yangilaş

1.3.0 versiyasidan boşlab Kadr özini yangilaydi — [Yangilanişlar](Updates-uz) ga qarang.

Qölda ham böladi: yangi versiyani eskisining ustiga örnatsangiz bas, avvalgisini öçiriş kerak emas. Örnatuvçi
işlab turgan dasturni özi yopadi, fayllarni almaştiradi, sozlamalar esa saqlanadi.

Har bir versiyada nima özgargani —
[CHANGELOG](https://github.com/xackera/Kadr/blob/main/CHANGELOG.md) da.

## Öçiriş

**Windows parametrlari → Ilovalar → Kadr → Öçiriş** (yoki Boşqariş panelidagi «Dasturlar va komponentlar»).

Öçirişda sozlamalar va jurnallar `%LocalAppData%\Kadr` papkasida qoladi — qaytadan örnatsangiz kerak böladi.
Agar kerak bölmasa, bu papkani qölda öçiring. Saqlangan skrinşot va videolarga dastur tegmaydi.
