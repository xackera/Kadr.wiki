# Sozlamalar

[Русский](Настройки) · [English](Settings-en) · **Özbekça** · [Ўзбекча](Settings-uz-Cyrl) ·
[Boş sahifa](Home-uz)

Sozlamalar oynasi: trey menyusi → **Sozlamalar** yoki Kadr ni «Start» menyusidan işga tuşiriş. Özgarişlar
darhol qöllanadi va saqlanadi, «Saqlaş» tugmasi yöq.

![Interfeys tili qayta işga tuşirmasdan özgaradi](https://raw.githubusercontent.com/xackera/Kadr/main/assets/demo/language.gif)

## Umumiy

- **Interfeys tili** — rus, ingliz, özbek yangi lotin yozuvida (2026-yil alifbosi) yoki özbek kirill yozuvida.
  Odatda «Windows'da qanday bölsa»: til tizimdan olinadi, tizim tili qöllab-quvvatlanmasa esa ingliz tili
  boladi. Darhol, qayta işga tuşirmasdan özgaradi va hammasiga tegişli: oynalar, trey menyusi va
  bildirişnomalar. Tilni örnatişda, «Qöşimça vazifalar» varağida ham tanlaş mumkin.
- **Windows bilan birga işga tuşirilsin** — Kadr jim, töğridan töğri treyga tuşadi.
- **Ovozsiz rejim** — tovuşsiz, muvaffaqiyatli amallar haqida bildirişnomasiz, bajariliş oynalarisiz va siçqon
  tugmalari bilan çaqirişsiz. Trey menyusidan ham özgartiriladi.
- **Treyda bosilganda** — belgiçani çap tugma bilan bosiş nima qiladi: tanlaş paneli (skrinşot, video, davomiy
  oliş), soha skrinşoti, video yoziş yoki davomiy skrinşot oliş.
- **Yangilanişlar**: «Yangilanişlar kunda bir marta tekşirilsin» belgisi (odatda öçirilgan) va «Hozir tekşiriş»
  tugmasi, [Yangilanişlar](Updates-uz) ga qarang.

## Tezkor tugmalar

Umumiy birikmalar, muharrir tugmalari va siçqon tugmalari bilan çaqiriş — batafsil
[Tezkor tugmalar](Hotkeys-uz) sahifasida.

## Skrinşotlar

- **Qayerga saqlaş**: kompyuterga, almaşiş buferiga yoki ikkisiga ham; papka va fayl nomi şabloni.
- **Format**: PNG yoki JPEG, sifatini tanlab (50–100).
- **Muharrir**: muharrir har doim yoqilsin, obyektlar soyasi çizilsin, odatdagi asbob, soha atrofida ekranni
  xiralaştiriş (0–90 %).
- **Muharrir panellari**: asboblar panelida va amallar panelida qaysi tugmalar bölsin
  ([Muharrir](Editor-uz) ga qarang).
- **Boşqalar**: «Faol monitor skrinşoti» qaysi monitorni oladi (faol oynasi borini yoki körsatkiç ostidagini),
  siçqon körsatkiçi körsatilsin, tanlangan soha eslab qolinsin, zatvor tovuşi (içki yoki öz `.wav` fayli),
  saqlaşdan söng fayl oçilsin.

Batafsil — [Skrinşotlar](Screenshots-uz) va [Muharrir](Editor-uz).

## Video

Papka va nom şabloni, sifat, eng uzun davomiylik, mikrofon, tizim tovuşi, veb-kamera, körsatkiç va bosişlarni
yoritiş, yoziş paytidagi boşqariş paneli, yoziş boşi va oxiri tovuşlari, soha tanlangan zahoti yozişni boşlaş.
Batafsil — [Video yoziş](Video-recording-uz).

## Dastur haqida

Versiya, sozlamalar faylining yöli, **Jurnallar papkasini oçiş** va **Ma'lumotlar papkasini oçiş** tugmalari,
litsenziya.

## Ma'lumotlar qayerda turadi

| Nima | Qayerda |
|---|---|
| Sozlamalar | `%LocalAppData%\Kadr\settings.json` |
| Jurnallar | `%LocalAppData%\Kadr\log\main-<sana>.log` (dastur) va `video-<sana>.log` (video yoziş) |

`settings.json` — oddiy matn fayli. Uni boşqa kompyuterga köçiriş yoki hamma sozlamalarni boşidagiday qaytariş
uçun öçiriş mumkin (undan oldin Kadr ni yoping: trey menyusi → **Çiqiş**).

### Koçma rejim

`Kadr.exe` yonida `portable` nomli boş fayl (kengaytmasiz) yotsa yoki dastur `--portable` kaliti bilan işga
tuşirilsa, sozlamalar va jurnallar `%LocalAppData%` örniga dastur yonidagi `data` papkasida turadi. Bu rejim
fleşkadagi yoki öz papkangizdagi nusxa uçun; `Program Files` ga oddiy örnatişda kerak emas.

## Buyruq satri

Kadr allaqaçon işlab turgan bölsa, buyruq işlab turgan nusxaga uzatiladi; işlamayotgan bölsa — dastur işga
tuşadi va buyruqni bajaradi.

| Kalit | Amal |
|---|---|
| `-r`, `--region` | Soha skrinşoti |
| `-w`, `--window` | Faol oyna skrinşoti |
| `-m`, `--monitor` | Faol monitor skrinşoti |
| `-d`, `--desktop` | Hamma monitorlar skrinşoti |
| `-v`, `--video` | Video yozişni boşlaş yoki töxtatiş |
| `-c`, `--scroll` | Davomiy skrinşot oliş |
| `-u`, `--exit` | Işlab turgan Kadr ni yopiş |
| `-s`, `--silent` | Sozlamalar oynasisiz, töğridan töğri treyga işga tuşiş |
| `--portable` | Koçma rejim (yuqorida) |

Masalan: `"C:\Program Files\Kadr\Kadr.exe" -r` — siçqon tugmasiga yoki klaviatura makrosiga biriktiriş qulay.
