# Video yoziş

[Русский](Запись-видео) · [English](Video-recording-en) · **Özbekça** · [Ўзбекча](Video-recording-uz-Cyrl) ·
[Boş sahifa](Home-uz)

Kadr ekranning tanlangan sohasini MP4 ga yozadi (video H.264, tovuş AAC) — bunday fayl hamma yerda oçiladi va
messenjerlarga töğri keladi. Tizim va mikrofon tovuşini yoziş, kadrga veb-kamera qöşiş va siçqon bosişlarini
yoritiş mumkin.

![Sohani boşqaruv paneli bilan yoziş](https://raw.githubusercontent.com/xackera/Kadr/main/assets/demo/video.gif)

## Qanday yoziladi

1. `Ctrl+Shift+PrtScr` ni bosing (yoki trey menyusi → **Video yozib oliş**).
2. Sohani skrinşotdagiday tanlang yoki butun ekranni yoziş uçun ekranga bosing. Ramkani tutqiçlar bilan
   töğrilaş mumkin.
3. Boşqariş paneli çiqadi. Unda veb-kamerani, mikrofonni va tizim tovuşini yoqiş yoki öçiriş mumkin.
4. **Start** ni yoki `Enter` ni bosing. `Esc` — bekor qiliş.
5. Yoziş paytida panelda vaqt östib boradi. **Pauza**, **Yozişni tugatiş** va **Yozişni bekor qiliş** tugmalari
   bor (bekor qiliş videoni öçiradi).
6. Tugatiş uçun **Yozişni tugatiş** ni yoki yana `Ctrl+Shift+PrtScr` ni bosing.

`Shift+Pause` yozişni pauzaga qöyadi va qaytadan boşlaydi.

Yozilayotgan sohani ramka örab turadi. Na ramka, na boşqariş paneli videoga tuşmaydi.

**Sozlamalar → Video → Soha tanlangan zahoti yoziş boşlansin** ni yoqsangiz, yoziş «Start» ni bosmasdan
boşlanadi.

Tayyor video sozlamalardagi papkaga saqlanadi (odatda Iş stoliga), nomi esa
`Video-{YYYY}{MM}{DD}-{hh}{mm}{ss}` şabloni böyiça. Örniga qöyiladiganlar skrinşotlardagiday,
[Skrinşotlar](Screenshots-uz) ga qarang. «Video saqlandi» bildirişnomasiga bosilsa papka oçiladi.

## Sifat

**Sozlamalar → Video → Yoziş sifati**:

| Variant | Kadr balandligi, köpi bilan | Sekundiga kadr |
|---|---|---|
| Past | 480 | 15 |
| Örtaça (odatdagi) | 720 | 25 |
| Yuqori | 1080 | 30 |
| Yuqori+ | 1080 | 60 |
| Eng yuqori | 2160 | 30 |

Tanlangan soha bu qiymatdan balandroq bölsa, video mutanosib ravişda kiçraytiriladi; kiçik sohalar borligiça
yoziladi. 1080p 60 k/s va 4K rejimlari videokartaning apparat koderi bölmasa protsessorni qattiq band qiladi.

## Tovuş

**Sozlamalar → Video → Tovuş manbalari** da tanlanadi:

- **Mikrofon** — «Odatdagi mikrofon», aniq qurilma yoki «Mikrofonsiz»;
- **Tizim tovuşi** — karnay yoki quloqçinda eşitiladigan tovuş: çiqiş qurilmasi yoki «Tizim tovuşisiz».

Windows dasturlarga mikrofonga ruxsat bermagan bölsa, Kadr bildirişnoma körsatadi; unga bosilsa Windows
parametrlarining kerakli bölimi oçiladi.

## Veb-kamera

Kamerani **Sozlamalar → Video → Veb-kamera** da tanlang va startdan oldin paneldagi tugma bilan yoqing. Kamera
oynasi:

- yozilayotgan soha içida siçqon bilan suriladi;
- öng pastki burçagidan ölçami özgartiriladi;
- ikki marta bosilsa şaklini özgartiradi — burçaklari yumşatilgan tötburçak yoki doira.

Oynaning joyi, ölçami va şakli eslab qolinadi.

## Körsatkiç va bosişlar

- **Siçqon körsatkiçi körsatilsin** — körsatkiç videoda körinadi.
- **Siçqon körsatkiçi yoritilsin** — körsatkiç atrofida rangli dağ, körayotganga kuzatiş osonroq bölsin.
- **Siçqon bosişlari yoritilsin** — bosişlar doira bilan belgilanadi.

## Davomiylik va diskdagi joy

- **Eng uzun davomiylik** — odatda 180 daqiqa, 1 dan 600 gaça beriş mumkin. Yetganda yoziş özi tugaydi.
- Diskda 100 MB dan kam joy bölsa, yoziş boşlanmaydi. 300 MB dan kam qolganda Kadr ogohlantiradi, 90 MB dan kam
  qolganda esa yozişni özi tugatadi, toki video saqlanişga ulgursin.
- Video uçun papka mavjud bölmasa (masalan, tarmoq diski öçirilgan), video Iş stoliga saqlanadi.
