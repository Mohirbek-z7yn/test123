# Exhibition Registration — React + TypeScript PWA

Ko‘rgazma tashrifchilari uchun mobilga mos ro‘yxatdan o‘tish ilovasi.

## Ishga tushirish

```bash
npm install
npm run dev
```

Telefon orqali lokal tarmoqda tekshirish:

```bash
npm run dev -- --host 0.0.0.0
```

Kompyuteringiz va telefoningiz bir Wi-Fi tarmog‘ida bo‘lsin. Terminaldagi Network URL manzilini telefonda oching.

## Production build

```bash
npm run build
npm run preview
```

Hostingga `dist` papkasining ichidagi fayllarni joylang. PWA o‘rnatilishi uchun sayt HTTPS orqali ishlashi kerak (localhost ham test uchun ruxsat etiladi).

## Telefonga ilova sifatida o‘rnatish

- **Android:** saytni Chrome’da oching, brauzer menyusidan **Install app / Add to Home screen** ni bosing. Qo‘llab-quvvatlansa, sahifada “Ilovani o‘rnatish” tugmasi ham chiqadi.
- **iPhone:** saytni Safari’da oching, **Share** tugmasini bosing va **Add to Home Screen** ni tanlang.

Bu loyiha PWA (Progressive Web App). Bu uni telefon bosh ekraniga ilova sifatida qo‘shadi; Play Store yoki App Store’ga avtomatik joylamaydi.

## Kirish va saqlash

- Birinchi sahifada foydalanuvchi email yoki telefon usulini tanlab kiradi.
- Kirish profili, tugallanmagan forma va yuborilgan ro‘yxatdan o‘tish yozuvlari brauzerning `localStorage` xotirasida saqlanadi.
- Shu brauzer/profil orqali qayta ochilganda kirish ma’lumoti qoladi.
- Ma’lumotlar hozircha faqat shu qurilmada saqlanadi; boshqa telefon yoki kompyuterga o‘tmaydi.

**Muhim xavfsizlik eslatmasi:** email yoki telefon hozircha SMS/email-kod bilan tasdiqlanmaydi. Bu demo kirish bosqichi, haqiqiy akkaunt autentifikatsiyasi emas. Ma’lumotlarni barcha qurilmalarda umumiy bazada saqlash, SMS/email tasdiqlash, admin panel yoki xodimlar uchun login qo‘shish uchun backend va ma’lumotlar bazasi kerak.

## QR-kod

QR-kod sahifaning joriy manzilidan yaratiladi va `#login` sahifasini ochadi. Sayt domeni hostingga joylangandan keyin QR-kodni aynan yakuniy domen orqali chiqarib, bosmaga berish kerak. `localhost` manzilini bosib chiqarib bo‘lmaydi.

## Texnologiyalar

- React 18
- TypeScript
- Vite
- `qrcode.react`
- PWA manifest + service worker
