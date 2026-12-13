# anydb_valkey_proto

AnyDB Valkey(Redis) liniya protokoli kodlash-dekodlashning asosiy paketi bo‘lib, oqimli nol nusxalash RESP2/RESP3 kadrini tahlil qilish, 451 ta buyruq meta-ma’lumotlari strukturalari hamda ko‘p versiyali javob yozuvchisini taqdim etadi.

## Protokol muzokarasi va RESP2 bilan standart moslik

- Yangi mijoz ulanishlari va ichki skript chaqiruvlari RESP2 ni standart boshlang‘ich protokol sifatida qo‘llaydi, ulanish versiyasi esa `HELLO 2` / `HELLO 3` hamda `RESET` orqali almashtiriladi.
- `ScriptReply` va javob kodlovchisi RESP2 ga pasaytirishning to‘liq qoidalari ichida ishlaydi: RESP3 dagi bo‘sh qiymatlar, mantiqiy qiymatlar, yuqori aniqlikdagi o‘nlik kasrlar, xaritalar, to‘plamlar, pushlar va so‘zma-so‘z satrlar RESP2 sessiyasida Valkey 9.2 qoidalariga muvofiq avtomatik ravishda `$ -1`, `:1 / :0`, massivli satrlar va tekis massivlar ko‘rinishida yoziladi.
- Buyruqlar va parametrlar yuklamalari doimo ikkilik xavfsizlikni saqlaydi (dastlabki `&[u8]` kesmalari), UTF-8 ga majburiy o‘zgartirish yoki belgilarni kesib tashlashdan o‘tkazilmaydi.
