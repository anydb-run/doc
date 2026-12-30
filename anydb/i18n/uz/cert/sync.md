# Jonli yuklash va ko'p uchli yuborish

Sertifikat tuzilishi yoki yangilanishi tugagach, AnyDB sertifikatni avtomatik ravishda ichki xizmatlar va tashqi chegara tugunlariga taqsimlaydi, bunda maxfiy kalitni qo'lda nusxalash yoki onlayn jarayonlarni qayta ishga tushirish shart emas.

## Pochta xizmatlari bilan qayta ishga tushirishni talab qilmaydigan integratsiya

AnyDB pochta xizmati (`465` implicit TLS va `587` explicit STARTTLS) shifrlangan saqlangan sertifikat va maxfiy kalitlarni to'g'ridan-to'g'ri `anydb.tls_cert_store` tizim jadvalidan o'qiydi:

- Sertifikat avtomatlashtirish jarayoni tuzilish yoki yangilanishni yakunlagach, eng so'nggi sertifikat `anydb.tls_cert_store` jadvalidan yoziladi.
- Pochta xizmati sertifikat versiyasining yangilanganini aniqlagach, uni avtomatik ravishda jonli yuklaydi, onlayn ulanishlarni uzish yoki jarayonni qayta ishga tushirish shart emas.
- Agar sertifikatni qo'lda yoki tashqi konveyer orqali yozish kerak bo'lsa, boshqaruv porti interfeysi `POST /api/v1/tls-cert/upsert` dan foydalanish mumkin (keyingi versiyalarda shifrlangan SQL funksiyalari bir vaqtda taqdim etiladi, batafsil [Boshqaruv qismining mas'uliyati va tokenlar](../deploy/control.md) bo'limiga qarang).

## Bulutli CDN bog'lanishlari va TCP orqali yuborish

- CDN bog'lanishi: Sertifikat qo'shilganda yoki yangilanganda, trigglerlar faollashtirilgan barcha CDN bog'lanishlari uchun yangi avlod vazifalarini yaratadi, bu Aliyun CDN / ESA, Cloudflare SaaS va Tencent Cloud EdgeOne uchun sertifikatlarni avtomatik sinxronlashtirish va muddati o'tgan bulutli sertifikatlarni kundalik tozalashni ta'minlaydi.
- TCP yuborish: Sertifikatni sozlangan tashqi maqsad nuqtasiga yuborish qo'llab-quvvatlanadi; maqsad faollashtirilganda yoki sertifikat yangilanganda, yuborish jarayoni `anydb.invoke('/cert/push')` triggleri orqali avtomatik ravishda ishga tushiriladi.

## Ogohlantirishlar va xatoliklarni tashxislash

- Sertifikat tuzilishi, yuborish yoki kundalik tozalash vazifalarining takror urinishlari tugagach, ma'lumot `ops.err_log` ga yoziladi va triggler `anydb.invoke('/cert/alert')` orqali ogohlantirish funksiyasi ishga tushib, bildirishnoma yuboriladi.
- Agar funksiya vaqtincha ishlamasa, ro'yxatdan o'tgan rejalashtirilgan skanerlash vazifasi `cert-scan` funksiya tiklangach, zaxira sifatida kutilmoqda bo'lgan vazifalarni avtomatik o'z zimmasiga oladi.
- Trigglerlarni yetkazib berish o'ziga bog'liq muvaffaqiyatsizliklar yoki siklni oldini olish yozuvlari haqida [Trigglerlar orqali funksiya qo'ng'iroqlari](../fn/trigger.md) asosida `anydb.trigger_error` ni tekshirish mumkin.

## Keyingi qadamlar

- [Ochish va joylashtirish](./provision.md): Sertifikat holati jadvali, trigglerlar va rejalashtirilgan vazifalarni joylashtirish bosqichlarini ko'rib chiqing.
- [Pochta ochish va domen tasdiqlash](../mail/provision.md): Avtomatik tayyorlangan domen sertifikatlaridan foydalanib, shifrlangan xabar yuborish va olishni yoqing.
