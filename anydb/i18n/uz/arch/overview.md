# Arxitektura umumiy koʻrinishi

AnyDB protokol ulanishini, funksiyalar runtime'ini, munosabatli ma'lumotlar bazasini va korreksion kodli obyekt saqlashni bitta jarayon platformasida integratsiya qiladi, kerak bo'lganda mustaqil kengaytiriladigan ro'l tugunlariga bo'ladi.

```mermaid
flowchart TD
  subgraph app["Funksiyalar runtime'i va kengaytirilgan xizmatlar"]
    direction LR
    WEB["DNS / Sertifikatlar / Email<br>Kerak bo'lsa yoqiladi"]
    WK["Funksiyalar ishga tushirish muhiti<br>Ichki workerd"]
    CRON["Rejalashtirilgan vazifalar<br>pg_cron / triggerlar"]
  end

  subgraph db["Ma'lumotlar bazasi va interfeys qatlami"]
    direction LR
    PG["PostgreSQL protokoli<br>pgvector / to'liq matn qidiruvi"]
    KV["Taqsimlangan kalit-qadrov va tranzaksiyalar<br>LSM / ikki bosqichli aralash kesh"]
    S3["S3 obyektlar shlyuzi<br>9000"]
  end

  subgraph obj["Obyektlar saqlash qatlami"]
    direction LR
    OBJ[("Xato tuzatish kodli obyektlar saqlash<br>Qatlamli siqish / onlayn issiq kengaytirish")]
    CON["QuePaxa konsensusi<br>MementoHash marshruti"]
  end

  subgraph base["Pastki qatlam dvigateli"]
    direction LR
    HIO["hio asinxron runtime<br>io_uring / yadroga bog'lash / ulanishni uxlantirish"]
    DISK["Saqlash vositasi<br>Mahalliy papka / Linux yalpi NVMe"]
  end

  WEB --> WK
  CRON -. uyg'otish .-> WK
  WK ==>|SQL o'qish/yozish| PG
  WK ==>|Obyekt o'qish/yozish| OBJ
  PG ==> KV
  KV ==>|WAL / SST| OBJ
  S3 ==> OBJ
  OBJ -. Topologiya a'zosi .-> CON
  OBJ --> HIO
  OBJ --> DISK
```

## Qatlamli hujjatlar navigatsiyasi

- [Obyektlar saqlash qatlami](./storage.md): S3 protokoli mosligi, xato tuzatish kodlashi, qatlamli siqish, issiq kengaytirish, konsensus marshruti va yalpi disklarga to'g'ridan-to'gir yozish.
- [Relatsion ma'lumotlar bazasi qatlami](./db.md): PostgreSQL mosligi, obyektlar saqlashga yo'naltirilgan kalit-qadrov dvigateli, ikki bosqichli kesh, holatsiz hisoblash va taqsimlangan tranzaksiyalar.
- [Funksiyalar ishga tushirish muhiti va kengaytirilgan xizmatlar](./runtime.md): ichki `workerd` funksiyalar runtime, taqsimlangan rejalashtirilgan vazifalar, elektron pochta, sertifikatlar va domen nomlari tahlili.

## Qatlamlar qanday birlashtiriladi

Qatlamli bo'lish bir qancha mikroservislar o'rtasida muntazam yuborilishini anglatmaydi. AnyDB ikkita mexanizm orqali barcha imkoniyatlarni bitta butunlikka birlashtiradi.

- Bir jaron ichida to'g'ridan-to'gir ulanish va tugunlar orasida shaffof almashtirish:

  Bir serverda joylashtirilganda, qatlamlar bir jaron ichida to'g'ridan-to'gir qo'ng'irib qilinadi, tarmoq serializatsiya xarajatlari mavjud emas.

  Bir nechta kompyuterga ajratilganda, shu bir interfeys tugunlar orasidagi QUIC tarmoq qo'ng'iriqlariga avtomatik almashtiriladi (ichki tarmoqda shifrlashsiz + CRC32C tekshiruv orqali xarajatlar kamaytiriladi, ochiq tarmoqda ikki tomonlama TLS shifrlangan autentifikatsiya yoqiladi), yuqori qatlam mantiqi o'zgarmaydi.

- Kerak bo'lganidek modul kesish va papka asosidagi rollarni tashkil etish:

  Server tomonida kompilyatsiya davrida modullarni kerakligicha kesish qo'llab-quvvatlanadi; ish vaqtida konfiguratsiya papkasiga mos `.nt` faylni joylashtirish orqali ushbu server roli belgilanadi.

  Bitta image ham to'liq funktsional bir tugunni ishga tushirishi, ham sof saqlash tuguni, konsensus guvoh tuguni, orqa fonda birlashtirish tuguni yoki holatsiz protokol shlyuziga ajratilishi mumkin.

## Ko'p ijaralik boshqaruv

Birlashtirilgan ko'p ijaralik mexanizm barcha protokollar bo'ylab o'tib, son-sanqsiz tashkilotlarning xavfsiz holda bitta klasterdan birga foydalanishini ta'minlaydi.

- Yengil ajratish: ma'lumotlar fazosi va ruxsatnomalar tashkilot va ma'lumotlar bazasi bo'yicha ajratiladi; bo'sh tashkilotlar deyarli doimiy jaronlar va xotirani band qilmaydi.
- Vaqtni o'tkazish va kvotalar: tashkilot, ma'lumotlar bazasi, rol va sessiya – to'rt darajali vaqt cheklovi qo'llab-quvvatlanadi, PostgreSQL va S3 resurs kvotalari birlashtirilgan holda cheklanadi.
- Rejalik o'lchash: hisoblash, o'qish/yozish va saqlash hajmlari tashkilot bo'yicha uzluksiz hisoblanadi, bu to'lovlarni hisoblash va xarajat taqsimotiga to'g'ridan-to'gir ulanishni osonlashtiradi.

## Keygi qadam

- [Obyektlar saqlash qatlami](./storage.md): barqaror asos loyihasini chuqur o'rganish.
- [Relatsion ma'lumotlar bazasi qatlami](./db.md): taqsimlangan tranzaksiyalar va kesh mexanizmlarini chuqur o'rganish.
- [Funksiyalar ishga tushirish muhiti va kengaytirilgan xizmatlar](./runtime.md): funksiyalar runtime va rejalashtirilgan vazifalarni chuqur o'rganish.
- [Ishlab chiqarish muhiti](../deploy/dev.md): Docker orqali mahalliy kompyuterdagi bir tugun instansini tez ishga tushirish.
