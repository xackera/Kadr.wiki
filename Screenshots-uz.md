# Skrinşotlar

[Русский](Скриншоты) · [English](Screenshots-en) · **Özbekça** · [Ўзбекча](Screenshots-uz-Cyrl) ·
[Boş sahifa](Home-uz)

![Soha skrinşoti va ekran ustidagi muharrir](https://raw.githubusercontent.com/xackera/Kadr/main/assets/demo/editor.gif)

## Tört rejim

| Rejim | Odatdagi tugmalar | Nima böladi |
|---|---|---|
| Ekran sohasi | `PrtScr` | Ekran töxtaydi, siz soha tanlaysiz, xohlasangiz ustiga çizasiz va saqlaysiz. |
| Faol oyna | `Alt+PrtScr` | Hozir fokusda turgan oyna darhol olinadi. |
| Faol monitor | `Shift+PrtScr` | Faol oynasi bor monitor yoki körsatkiç ostidagi monitor darhol olinadi — sozlamalarda qanday tanlangan bölsa. |
| Hamma monitorlar | `Ctrl+PrtScr` | Butun iş stoli hamma monitorlari bilan darhol olinadi. |

Tugmalar sozlamalarda özgartiriladi — [Tezkor tugmalar](Hotkeys-uz) ga qarang. Soha skrinşotini treydan ham
boşlaş mumkin: belgiçani çap tugma bilan bosib (tanlaş paneli) yoki öng tugma menyusi → **Skrinşot oliş**.

## Soha skrinşoti

1. `PrtScr` ni bosing. Ekran töxtaydi va xiralaşadi.
2. Siçqonning çap tugmasini bosib turib soha tanlang. Ramka yonida uning ölçami piksellarda körsatiladi.
   Butun ekranni oliş uçun siçqonni surmasdan şunçaki bosing.
3. Ramkani töğrilaş mumkin:
   - burçaklar va tomonlardagi 8 tutqiçdan birini tortib;
   - örtasidan olib butunlay surib;
   - öq tugmalari — 1 pikselga suriş, `Shift` + öqlar — ölçamini 1 pikselga özgartiriş;
   - `Ctrl+A` — butun monitorni tanlaş.
4. Nima kerak bölsa çizing — [Muharrir](Editor-uz) ga qarang.
5. `Enter` ni yoki yon paneldagi ✓ ni bosing.

Siçqonning öng tugmasi qadamba-qadam bekor qiladi: avval obyekt tanlovini oladi, söng sohani bekor qiladi,
keyin skrinşot rejimini yopadi. `Esc` saqlamasdan darhol yopadi.

### Bir neçta monitor

Hamma ekranlar birdan xiralaşadi, tanlaşni istalganida qiliş mumkin. Butun ekran unga bosib yoki körsatkiç
kerakli monitorda turganda `Ctrl+A` bilan tanlanadi. Bitta soha ikki monitor çegarasidan ötmaydi: ramka doim
bitta ekran içida qoladi. Hamma monitorlarni bitta rasmga oliş uçun `Ctrl+PrtScr` dan foydalaning.

Soha atrofidagi ekran xiraligi darajasi sozlanadi: **Sozlamalar → Skrinşotlar → Soha atrofida ekranni
xiralaştiriş** (0–90 %).

### Yon amallar paneli

| Tugma | Tugmalar | Amal |
|---|---|---|
| Aa | — | Tanlangan sohadagi matnni tanib oliş va almaşiş buferiga nusxalaş. |
| Nusxalaş | `Ctrl+C`, `Ctrl+Insert` | Rasmni almaşiş buferiga nusxalaş. |
| Çop etiş | `Ctrl+P` | Printerda çop etiş. |
| Saqlaş | `Ctrl+S` | Nom va papkani tanlab faylga saqlaş. |
| ✓ Tayyor | `Enter` | Saqlaş yoki nusxalaş — sozlamalarda qanday berilgan bölsa. |
| ✕ Yopiş | `Esc` | Saqlamasdan yopiş. |

### Muharrirsiz

**Sozlamalar → Skrinşotlar → Muharrir har doim yoqilsin** belgisini olsangiz, surat soha tanlangandan söng
siçqon tugmasini qöyib yuborganingizda darhol olinadi. Bu xulqni bir martaga özgartiriş uçun skrinşotni treydan
boşlaganda `Ctrl` ni bosib turing.

## Skrinşot qayerga saqlanadi

«Tayyor» tugmasi va `Enter` bilan skrinşot **Sozlamalar → Skrinşotlar** da berilganiça saqlanadi:

- **Skrinşotni kompyuterga saqlaş** — tanlangan papkaga (odatda Iş stoliga);
- **Skrinşotni almaşiş buferiga nusxalaş** — messenjer yoki hujjatga darhol qöyiş uçun;
- ikkisini birga yoqiş ham mumkin.

Fayl nomi şablon bilan beriladi, odatda `Skrinşot-{YYYY}{MM}{DD}-{hh}{mm}{ss}`. Örniga qöyiladiganlar:

| Belgi | Ma'nosi |
|---|---|
| `{YYYY}` `{MM}` `{DD}` | Yil, oy, kun |
| `{hh}` `{mm}` `{ss}` | Soat, daqiqa, sekund |
| `{w}` | Faol bölgan oynaning sarlavhasi |
| `{n}` `{nn}` `{nnn}` | Tartib raqami: 1, 01, 001 |

Format — PNG yoki JPEG (JPEG uçun sifat tanlanadi). **Saqlaşdan söng faylni oçiş** ni yoqiş mumkin — surat
Windows'da rasmlar uçun belgilangan dasturda oçiladi.

Saqlaşdan söng bildirişnoma çiqadi; unga bosilsa fayl turgan papka oçiladi.

## Foydali sozlamalar

- **Faol monitor skrinşoti uçun** — faol oynasi bor monitor (odatda) yoki siçqon körsatkiçi ostidagi monitor.
- **Tanlangan soha eslab qolinsin** — keyingi martada ramka öşa joyda paydo böladi.
- **Siçqon körsatkiçi körsatilsin** — körsatkiç skrinşotga tuşadi.
- **Tovuş eşittirilsin** — zatvor tovuşi; öz `.wav` faylini tanlaş mumkin.
- **Skrinşot uçun siçqonning ikki tugmasi birga** — soha skrinşotini oliş uçun çap va öng tugmani birga bosing
  («Tezkor tugmalar» varaği).
