# Davomiy skrinşot oliş

[Русский](Скриншот-с-прокруткой) · [English](Scrolling-screenshot-en) · **Özbekça** ·
[Ўзбекча](Scrolling-screenshot-uz-Cyrl) · [Boş sahifa](Home-uz)

Ekranga siğmaydigan narsani oladi: uzun veb-sahifa, yozişmalar, hujjat, jadval. Kadr tarkibni siçqon ğildiragi
bilan özi aylantiradi va kadrlarni bitta uzun rasmga ulaydi.

![Avtomatik aylantiriş va kadrlarni bitta rasmga ulaş](https://raw.githubusercontent.com/xackera/Kadr/main/assets/demo/scrolling.gif)

## Qanday qilinadi

1. Rejimni boşlang: trey menyusi → **Davomiy skrinşot oliş**, tanlaş panelidagi tugma (treydagi belgiçani çap
   tugma bilan bosiş) yoki buyruq satridan `Kadr.exe -c`. Bu rejimning öz tezkor tugmasi yöq, ammo uni treydagi
   belgiçani çap tugma bilan bosişga biriktiriş mumkin: **Sozlamalar → Umumiy → Treyda bosilganda**.
2. Aylantirilişi kerak sohani tanlang — masalan, saytning şapkasi va yon menyularisiz sahifa matnini. Surmasdan
   bosiş butun ekranni tanlaydi. Sohaning eng kiçik ölçami — 64×64 piksel.
3. **Olişni boşlaş** ni yoki `Enter` ni bosing.
4. Körsatkiçni soha içiga olib kiring va uşlab turing — avtomatik aylantiriş boşlanadi. Soha yonida ulangan
   rasmning önaki körinişi östib boradi. Körsatkiçni sohadan olsangiz, aylantiriş töxtaydi va eslatma çiqadi.
5. Oliş özi töxtaydi: tarkib aylanişdan qolganda (sahifa tugaganidan taxminan bir yarim sekund keyin) yoki
   rasmning balandligi 32 768 pikselga yetganda.
6. Paneldan amalni tanlang:

| Tugma | Tugmalar | Amal |
|---|---|---|
| ✓ Tayyor | `Enter` | Saqlaş yoki nusxalaş — skrinşot sozlamalarida qanday berilgan bölsa. |
| Nusxalaş | `Ctrl+C` | Almaşiş buferiga nusxalaş. |
| Saqlaş | `Ctrl+S` | Nom tanlab faylga saqlaş. |
| ✕ Yopiş | `Esc` | Saqlamasdan yopiş. |

Natija qayerga va qanday nom bilan saqlanişi oddiy skrinşotlardagiday, [Skrinşotlar](Screenshots-uz) ga qarang.

## Maslahatlar

- Faqat aylanadigan qismini tanlang. Sohaga tuşib qolgan qadalgan şapkalar, suzuvçi tugmalar va bannerlar har bir
  kadrda qaytariladi va ulaşga xalaqit beradi.
- Oliş paytida Kadr özi aylantiradi: soha içidagi bosişlaringiz va siçqon ğildiragi vaqtinça bloklanadi, toki
  ulaş tasodifan buzilmasin. Kadr paneli esa işlab turadi.
- Animatsiyalar, özi oynaydigan video va aylantiriş paytida yuklanadigan reklama ulaşda çok qoldiriş mumkin.
  Şunday bölsa, sohani torroq tanlab qaytadan urinib köring.
