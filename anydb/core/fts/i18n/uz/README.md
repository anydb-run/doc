# anydb_fts_core

Aniq SQL dialektlari va saqlash dvigatellaridan mustaqil bo‘lgan ko‘p tilli to‘liq matnli so‘zlarga ajratish va qidiruv yadrosi; pastki qatlamda xitoycha hamda aralash matnlarni so‘zlarga ajratish uchun [mcut](https://crates.io/crates/mcut) asosida ishlaydi, so‘z shakllarini birlashtirish uchun [lexf](https://crates.io/crates/lexf) dan foydalanadi; `core/expr`, `engine/fts` hamda Valkey to‘liq matnli qidiruv modulida qayta ishlatiladi.

## Asosiy imkoniyatlar

- `TsConfig` ni birlashtirish (avtomatik til aniqlash, soddalashtirilgan va an’anaviy xitoycha, ingliz, fransuz, nemis, ispan, rus, arab, hind, yapon va koreys tillarini qo‘llab-quvvatlaydi)
- `TsVector` ni tuzish va serializatsiya qilish (`<->` va `<N>` fraza masofasi qidiruvlarini qo‘llab-quvvatlash uchun 1-asosli so‘z pozitsiyasi ma’lumotlarini saqlab qoladi)
- `TsQuery` ni tahlil qilish va hisoblash (prefiks mosligi, og‘irlik filtri, bulev va fraza operatorlari, `ts_rank` moslik baholash)
