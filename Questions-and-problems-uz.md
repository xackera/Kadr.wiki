# Savollar va muammolar

[Русский](Вопросы-и-проблемы) · [English](Questions-and-problems-en) · **Özbekça** ·
[Ўзбекча](Questions-and-problems-uz-Cyrl) · [Boş sahifa](Home-uz)

## Örnatişda Windows «Windows kompyuteringizni himoya qildi» deydi

Örnatuvçi pulli işlab çiquvçi sertifikati bilan imzolanmagan, şuning uçun SmartScreen filtri uni tanimaydi.
**Batafsil → Baribir işga tuşiriş** ni bosing. Kadr ni faqat şu omborning
[Releases](https://github.com/xackera/Kadr/releases) sahifasidan yuklab oling.

## PrtScr «Qayçi» ni yoki boşqa skrinşot dasturini oçadi

Kadr işlab turganini tekşiring — belgiçasi treyda böliş kerak. Kadr öz birikmalarini boşqa dasturlardan oldin
ilib oladi. Windows parametrlarida PrtScr «Qayçi» ga biriktirilgan bölsa, **Sozlamalar → Tezkor tugmalar** da
**PrtScr ni ilib oliş öçirilsin** tugmasi böladi — uni bosing. Öşa tugmaga boşqa skrinşot dasturi sozlangan
bölsa, uni öçiriş yoki undagi tugmani özgartiriş yaxşiroq.

## Tezkor tugma işlamaydi

- Birikma **Sozlamalar → Tezkor tugmalar** da berilganini va maydon boş emasligini tekşiring.
- Administrator nomidan işga tuşirilgan ba'zi dasturlar tugmalarni oddiy dasturlarga ötkazmaydi. Birikma faqat
  bitta şunday dasturda işlamasa, bu Windows ning çeklovi.

## Skrinşot olişda tovuş yöq

- **Sozlamalar → Skrinşotlar → Tovuş eşittirilsin** belgisi qöyilganmi?
- **Ovozsiz rejim** yoqilmaganmi (trey menyusi)? Unda tovuşlar öçirilgan.
- «Zatvor tovuşi» yonidagi **Tinglaş** ni bosing. Jimlik bölsa — Windows tizim tovuşlarining balandligini va
  tanlangan çiqiş qurilmasini tekşiring. Öz faylingiz tanlangan bölsa, içki tovuşni qaytariş uçun **Tiklaş** ni
  bosing.

## Matnni tanib oliş işlamaydi yoki harflarni çalkaştiradi

Kadr Windows ning tanib oliş dvigatelini işlatadi, u tizimda örnatilgan tillar bilan işlaydi. Kerakli tilni
**Windows parametrlari → Vaqt va til → Til va mintaqa** da qöşing. Bir tusli fondagi tiniq matn eng yaxşi
tanib olinadi; mayda matnni skrinşotdan oldin ekranda kattalaştirib oling.

## Video yoziş boşlanmaydi

- **«Mikrofonga ruxsat berilmagan»** — bildirişnomaga bosing va Windows parametrlarida ilovalarga mikrofondan
  foydalanişga ruxsat bering. Yoki **Sozlamalar → Video** da «Mikrofonsiz» ni tanlang.
- **«Joy tugadi»** — video papkasi turgan diskda 100 MB dan kam joy qolgan. Joy boşatib oling yoki boşqa papka
  tanlang.
- **«Ekrandan oliş qöllab-quvvatlanmaydi»** — Windows 2004-versiyadan eski. Windows ni yangilang.

## Video sekinlaşadi

**Sozlamalar → Video → Yoziş sifati** da pastroq sifatni tanlang. 1080p 60 k/s va 4K rejimlari videokartaning
apparat koderi bölmasa protsessorni qattiq band qiladi. Yozilayotgan sohani kiçraytiriş ham yuklamani kamaytiradi.

## Davomiy skrinşot xato ulangan

Faqat sahifaning aylanadigan qismini tanlang — qadalgan şapkalar va suzuvçi tugmalarsiz, körsatkiçni esa soha
içida tuting. Batafsil — [Davomiy skrinşot oliş](Scrolling-screenshot-uz).

## Yangilaniş örnatilmaydi

- **«Nazorat summasi töğri kelmadi»** — fayl yuklanişda buzilgan. Qaytadan urinib köring; takrorlansa,
  örnatuvçini [Releases](https://github.com/xackera/Kadr/releases) sahifasidan yuklab, qölda örnating.
- **«Yangilaniş bekor qilindi»** — administrator huquqlarini söragan Windows oynasida «Yöq» bosilgan.
  Yangilanişlarni yana tekşirib, tasdiqlang.
- **«Yangilaniş örnatilmadi»** — bildirişnomaga bosing, örnatiş jurnali oçiladi; uni Issues dagi vazifaga
  ilaştiring.
- **«GitHub sörovlarni vaqtinça çekladi»** — GitHub bir manzildan soatda 60 dan köp sörov ötkazmaydi; kutib,
  keyinroq tekşiring.
- **«Örnatiş» tugmasi yöq, faqat «Reliz sahifasini oçiş»** — Kadr nusxasi koçma yoki manbalardan yiğilgan,
  bunday nusxalar özini yangilamaydi.

## Xato haqida qanday xabar beriş

[Issues](https://github.com/xackera/Kadr/issues) sahifasida vazifa yarating va ilaştiring:

- Kadr versiyasi (**Sozlamalar → Dastur haqida**) va Windows versiyasi;
- nima qilgandingiz va nima notöğri ketdi;
- öşa kunning jurnali: **Sozlamalar → Dastur haqida → Jurnallar papkasini oçiş**, `main-<sana>.log` fayli, muammo
  video bilan bölsa — yana `video-<sana>.log`.

Jurnallarda skrinşotlarning tarkibi yöq, ammo papkalarning yöllari va ularda Windows foydalanuvçisining nomi
bor — xohlasangiz, yuborişdan oldin ularni özgartirib qöying.
