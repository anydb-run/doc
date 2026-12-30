# Aktivlashtirish va joylashtirish

AnyDB sertifikat avtomatlashtirish moduli «ma'lumotlar bazasi holat jadvali + SQL triggery + rejadagi skanerlash + funksiya runtime» asosida to'liq jarayonda avtomatik chiqarish va yangilashni amalga oshiradi, sertifikatlarni `anydb.tls_cert_store` ga yozadi va email xizmati hamda ma'lumotlar bazasi uchun restartsiz issiq yuklashni ta'minlaydi.

Modul manba kodi `proto/cert/` da joylashgan, jarayon holati to'liq ma'lumotlar bazasi jadvalarida saqlanadi, vazifa holatini xotirada saqlashga tayanmaydi, jarayon qayta ishga tushirilgandan so'ng avtomatik tiklanadi.

## Tarkibi va bog'liqliklar

- `pg_cron`: `cron.nt` ni yoqilgach, rejadagi vazifalar orqali to'liq skanerlashni (`worker:///cert/scan`) muntazam ravishda ishga tushiradi.
- Funksiya runtime: `worker.nt` ni yoqish, sertifikat avtomatlashtirish funksiyasini joylashtirish va ma'lumotlar bazasiga bog'lash.
- Domeyn DNS interfeysi: Alibaba Cloud, Huawei Cloud, Tencent Cloud bulut DNS API orqali ACME `DNS-01` tekshiruv `TXT` yozuvlarini avtomatik o'qish, yozish va tozalashni qo'llab-quvvatlaydi.

## Joylashtirish bosqichlari

1. Maqsad ma'lumotlar bazasida `proto/cert/sql/` ostidagi boshlang'ich skriptlarni import qilish (jadval yaratish, holat funksiyalari, triggerlar va rejadagi skanerlash vazifalari
   - Traygerlar `anydb.invoke('/cert/scan')`, `anydb.invoke('/cert/push')`, `anydb.invoke('/cert/alert')` orqali funksiyani uyg'otadi, batafsil [Trayger orqali funksiya chaqirish](../fn/trigger.md) bo'yicha ko'ring.
   - Jadvaldagi vazifa skripti `50_cron.sql` har daqiqada skanerlash vazifasini ro'yxatdan o'tkazadi:

```sql
SELECT cron.schedule('cert-scan', '* * * * *', 'worker:///cert/scan');
```

2. Sertifikat avtomatlashtirish funksiyasini joylashtiring (`proto/cert/package/worker/`), `anydb.invoke` ishlatadigan yo'l bir xil funksiya kirish nuqtasiga moslanishini ta'minglang va [Ochish va joylashtirish](../fn/provision.md) bo'yicha funksiya kalitlarini sozlang (bulut DNS imtiyozlari va ACME hisob kaliti konvert orqali shifrlangan holda saqlanadi, kod paketiga yozilmaydi).
3. `cert.*` holat jadvaliga avtomatik boshqariladigan sertifikatlar uchun domen va mos DNS hisobini ro'yxatga oling.

`proto/cert/deploy.js` yuqorida aytilgan SQL import va funksiya joylashtirish jarayonini o'z ichiga olgan, uni to'g'ridan-to'g'ri avtomatlashtirilgan joylashtirish kirish nuqtasi sifatida ishlatish mumkin.

## Sertifikat berish va tozalash holat avtomati

- Sertifikat berish: navbatma-navbat yangi buyurtma yaratish, DNS challenge'ining kuchga kirishini kuting, ACME buyurtmasini poling qilish, CSR yuborish va sertifikatni saqlash; xatolikda eksponensial orqarishga o'tiladi, qayta urinishlar tugagach `ops.err_log` ga yoziladi va ogohlantirish funksiyasi uchun trigger ishga tushadi.
- DNS challenge tozalash: tasdiqlash yozuvi muddati tugagach avtomatik tozalash navbatiga o'tkaziladi; DNS o'zgartirishdan oldin egalik yozuvini tasdiqlang, tizim boshqaruvmagan `TXT` yozuvlarni xato o'chirishdan saqlaning.

## Keygi bosqich

- [Issiq yuklash va ko'p nuqtali yuborish](./sync.md): sertifikat e-pochta xizmatiga qanday issiq yuklanishini va bulut CDN yoki TCP maqsad nuqtalariga qanday yuborilishini o'rganing.
- [E-pochta ochish va domen tasdiqlash](
