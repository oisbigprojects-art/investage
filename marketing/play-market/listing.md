# Google Play: Investage ilovasi

Ilova: `uz.investage.app`, 1.0.0 (versionCode 1), Android 7.0+.
Turi: Trusted Web Activity. Ilova investage.uz ni to'liq ekranda ochadi. Sayt yangilansa, ilova ham o'zi yangilanadi.

## Fayllar

| Fayl | Nima uchun |
|---|---|
| `android-app/investage-1.0.0.aab` | Play Console'ga yuklanadigan fayl |
| `android-app/investage-1.0.0.apk` | Telefoningizga o'rnatib sinash uchun (Play'ga yuklanmaydi) |
| `marketing/play-market/feature-1024x500.png` | Feature graphic (majburiy) |
| `marketing/play-market/screens/1-bosh.png` … `4-test.png` | Telefon skrinshotlari, 1080×1920 (kamida 2 ta kerak) |
| `public/icon-512.png` | Ilova ikonkasi, 512×512 |
| `C:\Users\Hp\Documents\investage-keys\` | Imzo kaliti va paroli. **Zaxira nusxa oling, hech kimga bermang, commit qilmang.** |

`2-startaplar.png` skrinshotida saytdagi haqiqiy startaplar ko'rinadi. Ishlatish yoki ishlatmaslikni o'zingiz hal qiling.

## Do'kon sahifasi matni

**Ilova nomi** (30 belgigacha):
Investage: startap va investor

**Qisqa tavsif** (80 belgigacha):
Loyihangizga investor, sarmoyangizga yaxshi loyiha toping

**To'liq tavsif:**

Investage — O'zbekistondagi startaplar va investorlarni bog'laydigan platforma.

Loyihangiz bormi? G'oya bosqichida bo'lsa ham, uni joylang. Investorlar qisqa tanishtiruvni ko'radi, summa, ulush, jamoa va kontaktlarni esa faqat siz ruxsat berganlar ko'radi.

Sarmoyangiz bormi? Loyihalarni soha va bosqich bo'yicha qidiring, yoqqanini saqlang va egasidan batafsil ma'lumot so'rang.

Imkoniyatlar:
• Startap profili: tavsif, logotip, video pitch
• Yopiq ma'lumot faqat ruxsat bilan ochiladi
• Investor profili: qiziqish sohalari va odatiy chek hajmi
• «Startapingiz investorga tayyormi?» — 2 daqiqalik test va 100 ballik baho
• Google hisobi bilan tez kirish
• Telegram bot orqali bildirishnomalar
• Ilova bepul

Startap va investor bir-birini qayerdan topishini bilmay yurmasin.

**Kategoriya:** Biznes
**Teglar:** startap, investitsiya, biznes, investor, sarmoya
**Veb-sayt:** https://investage.uz
**E-mail:** (Play Console'ga o'zingiz kiritasiz; foydalanuvchilarga ko'rinadi)
**Maxfiylik siyosati:** https://investage.uz/maxfiylik

## Play Console'da so'raladigan bo'limlar (qoralama javoblar)

Har bir javobni yuborishdan oldin tekshiring: bu yuridik bayonot hisoblanadi.

- **Ilovaga kirish (App access):** ba'zi bo'limlar faqat ro'yxatdan o'tganlarga ochiq. Google tekshiruvchilari uchun alohida sinov hisobini oching va uning login/parolini shu bo'limga yozing. O'z shaxsiy hisobingizni bermang.
- **Reklama:** yo'q.
- **Kontent reytingi:** biznes ilovasi; zo'ravonlik, qimor va kattalar kontenti yo'q. Foydalanuvchilar o'zaro muloqot qiladi va kontent joylaydi — «ha» deb belgilanadi.
- **Maqsadli auditoriya:** 18+.
- **Moliyaviy xususiyatlar deklaratsiyasi:** ilova pul o'tkazmaydi, investitsiya qilmaydi va maslahat bermaydi; faqat odamlarni tanishtiradi. Bu savolni diqqat bilan to'ldiring.
- **Data safety (ma'lumot xavfsizligi):**
  - Yig'iladi: ism, e-mail, telefon (ixtiyoriy), foydalanuvchi kontenti (startap tavsifi, logotip, video havola), ilova ishlashi bo'yicha xatolik hisobotlari (Sentry).
  - Uzatishda shifrlanadi: ha (HTTPS).
  - Foydalanuvchi ma'lumotini o'chirishni so'rashi mumkin: ha — Sozlamalar → «Hisobni butunlay o'chirish».
  - Uchinchi tomonlarga sotilmaydi va reklama uchun berilmaydi.
  - Saytda boshqa analitika ulangan bo'lsa, uni ham qo'shing.
- **Hisobni o'chirish havolasi:** https://investage.uz/maxfiylik (6- va 7-bo'limlarda qanday o'chirish yozilgan).

## Qadamlar

1. **Developer hisobi.** https://play.google.com/console da ro'yxatdan o'ting: bir martalik $25, shaxsni tasdiqlash. To'lov va hujjatlarni o'zingiz kiritasiz.
2. **Ilova yaratish:** «Create app» → nom: Investage, til: o'zbek, turi: App, Free.
3. **Yuqoridagi bo'limlarni** to'ldiring: do'kon sahifasi, rasmlar, data safety, reyting va boshqalar.
4. **Yopiq test (closed testing):** shaxsiy hisob uchun majburiy. Kamida **12 tester 14 kun** davomida uzluksiz qo'shilgan bo'lishi kerak. Shundan keyingina production'ga ariza berish mumkin. Testers ro'yxatiga do'stlaringiz va jamoangizning Gmail manzillarini qo'shing. Ular ilovani bir necha marta ochib ko'rishi kerak.
5. **.aab ni yuklang:** Testing → Closed testing → Create release → `investage-1.0.0.aab`. «Play App Signing»ga rozi bo'ling.
6. **Muhim, yuklagandan keyin:** Test and release → App integrity → App signing bo'limidan **«App signing key certificate» SHA-256** ni nusxalab menga yuboring. Men uni `public/.well-known/assetlinks.json` ga qo'shaman. Busiz Play'dan o'rnatilgan ilovada tepada brauzer manzil paneli ko'rinib qoladi.
7. 14 kundan keyin: **Apply for production** → Google ko'rib chiqadi (odatda bir necha kun).

## Yangi versiya chiqarish

Sayt o'zgarsa, ilovani qayta yuklash shart emas. Ilovani faqat ikonka, nom yoki ranglar o'zgarganda qayta yig'ish kerak. Bunda `android-app/twa-manifest.json` da `appVersionCode` ni 1 ga oshirib, qayta build qilinadi.
