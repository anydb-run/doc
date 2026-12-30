# Funksiya runtime'asi va kengaytirilgan xizmatlar

Obyekt saqlash va munosabatli ma'lumotlar bazasi asosi ustida, AnyDB bir jarayon ichida serverless funksiya runtime'asini, taqsimlangan rejalashtirilgan vazifalarni hamda veb-sayt backend uchun keng qo'llaniladigan kommunikatsiya va domen infrastrukturasi qismlarini integratsiya qilgan.

## Serverless funksiya runtime'asi qatlami

Cloudflare ommaviy ochiq muhitidagi [workerd](https://github.com/cloudflare/workerd) dvigateli serverless funksiya runtime'asi sifatida integratsiya qilingan; JavaScript va WebAssembly kodlarini to'g'ridan-to'g'ri ishga tushirish qo'llab-quvvatlanadi, bu aqlli agentlar va dasturchilarga biznes mantig'ini ma'lumotlar yonida to'g'ridan-to'g'ri joylashish imkonini beradi.

- Bir jarayon orqali ma'lumotlar bazasi, obyekt saqlash va email bilan to'g'ridan-to'g'ri ulanish:

  Funktsiyalar AnyDB ning bir xil xizmat tizimi doirasida ishlaydi; qurilma bog'lanishlar orqali tashkilot ma'lumotlar bazasiga (faqat o'qish yoki o'qish-yozish), obyekt saqlash kovroklariga va email yuborish qobiliyatiga to'g'ridan-to'g'ri murojaat qilish mumkin.

  Biznes kodlarida tashqi ulanish zanjirlarini va uchinchi tomon API kalitlari to'plamini yig'ish shart emas, shuningdek tashqi tarmoq shlyuzi orqali qo'shimcha kechikish ham yo'q.

  Bir vaqtda shifrlash kalitlari boshqaruvi, standart `fetch` so'rovlari hamda chiqish tarmoq siyosati boshqaruvi taqdim etiladi.

- Atomar nashr va tranzaksiya tadbirlari orqali trigglash:

  Kod paketlari versiya ro'yxati orqali atomar nashr qilinadi va almashinadi; deploy qilishda bog'liq rejalashtirilgan vazifa sozlamalari avtomatik sinxronlanadi.

  Ma'lumotlar bazasi tranzaksiyasi outbox asosidagi tadbirlarni trigglash mexanizmi qurilmasi mavjud: biznes ma'lumotlarni yozish jarayonida bir xil tranzaksiya ichida triggl tadbiri ro'yxatga olinadi, bu ma'lumotlar commit va funksiya trigglashining qat'iy mosligini ta'minlaydi; yetkazib berish muvaffaqiyatsiz bo'lsa, eksponensial backoff bo'yicha avtomatik qayta urinish amalga oshiriladi.

- Ko'p ijarakori izolyatsiyasi va resurs himoya cheklovlari:

  V8 izolyatsiya shididi asosida ishlaydi; yadro asosida parallel instanslar soni cheklanadi, bir instans xotirasi (standart 64 MB) va bitta ishlatish vaqti cheklovi (standart 30 soniya) belgilanadi, bu xato skriptlarning tugunni ishdan chiqarishining oldini oladi.

## Rejalashtirilgan vazifalar qatlami

Taqsimlangan kalit-valiqli asosga qurilgan yagona rejalar qatlami: bitta dvigatel bir vaqtda ma'lumotlar bazasi davriy vazifalari va serverless funksiya taymer uyg'onishini qamrab oladi, tashqi rejalar tizimini alohida joylashtirish shart emas.

- `pg_cron` bilan moslik va xizmatlararo rejalar:

  Ma'lumotlar bazasi ichida `pg_cron` 1.6 ga qulay moslik mavjud; standart SQL orqali davriy va bir martalik taymer vazifalarini boshqarish hamda ijaro tarixini so'rov qilish mumkin.

  Bir xil rejalar dvigateli reja bo'yicha serverless funksiyalar yoki tadbir oqimlarini to'g'ridan-to'g'ri trigglash imkonini beradi; bu ma'lumotlarni muntazam tozalash, hisobotlarni muntazam tuzish va aqlli agentlarni taymer uyg'onishi uchun mos keladi.

- Taqsimotli takrorlashning oldini olish va nosozlik samarasi:

  Rejalar holati taqsimlangan kalit-valiqli bo'laklarda doimiy saqlanadi; bo'lak epoxa to'siqlari va vazifa ijaro cheklovi (standart 30 soniya) bilan birgalikda ijaro qabul qilish amalga oshiriladi.

  Har bir muddati kelgan vazifa bir vaqt nuqtasida faqat o'qish tuguni bitta bor qabul qiladi; agar ijaro tuguni o'rtasida ishdan chiqsa, ijaro cheklovi o'tgach boshqa tugun avtomatik o'z zimmaga oladi – vazifa yo'qotilmasligi va takrorlanmasligi ta'minlanadi.

- Tadbirlar orqali uyg'onish va parallel boshqaruvi:

  Rejalar sikli eng erta muddati kelgan vaqqa mos aniq uxlab uyg'onadi; yangi vazifa yozilishi yoki bo'lak almashinuvida darhol javob beradi, yuqori chastotali bo'sqiruv soraqlarining CPU sarfini oldini oladi. Bir vaqtda bitta tugundagi maksimal parallel soni cheklanadi, bu markazlashgan trigglashning pastki qatlamlarni buzishining oldini oladi。

## Email, sertifikatlari va domen yechimi

"Bir so'zda to'liq veb-sayt ishga tushirish" scenari uchun talabga qarab faollashtirilsa, veb-sayt backend uchun keng qo'llaniladigan tarmoq va kommunikatsiya infrastrukturasi qismlarini to'ldiradi; bir xil saqlash va ko'p ijarakori ruxsatlar tizimidan foydalanadi:

- Email xizmati: talabga qarab kiruvchi email qabul qilish va chiqish email yuborish qobiliyati faollashtiriladi; serverless funksiyalar bilan email ishlashni sinxronlashtirish qo'llab-quvvatlanadi.
- Sertifikatlar avtomatik so'rovi: domen TLS sertifikatlari markazlashtirilgan tarzda tekshiriladi, saqlanadi va yetkaziladi; ko'p domenli HTTPS operatsiyalari soddalashtiriladi.
- Rasmiy domen yechimi: ichki UDP/TCP rasmiy domen yechim xizmati mavjud; ma'lumotlar bazasi va obyekt saqlash bilan birga sayt hosting'ini bir joyda yakunlaydi。

## Keyingi qadam

- [Arxitektura umumiy ko'rinishi](./overview.md): qatlamli tuzilma, ko'p ijarakori boshqaruvi va har qatlam integratsiya mexanizmlarini eslash.
- [Ishlab chiqarish muhiti](../deploy/dev.md): Docker orqali bir tugunni tez ishga tushirib tajriba qiling.
- [Sozlamalar fayli referansi](../deploy/config.md): `worker.nt`, `cron.nt`, `mail.nt` va `dns.nt` sozlamalari tavsiflarini ko'ring.
- [Funksiya runtime'asini ochish va deploy qilish](../fn/provision.md): funksiyani nashr qilish, rejalashtirish ifodalarini sozlash va kalitlarni boshqarish.
- [Domen yechimi](../dns/provision.md): rasmiy zonalar, yozuvlar va dinamik sintez yozuvlari.
- [Sertifikatlar avtomatsiyasi](../cert/provision.md): avtomatik nashr, yangilash va restart'siz issik yuklash.
- [Email xizmati](../mail/provision.md): email xizmatini ochish, domen tasdiqlash va routing akkaunt sozlamalari.
