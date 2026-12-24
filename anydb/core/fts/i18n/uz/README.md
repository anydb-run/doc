# anydb_fts_core

Muayyan SQL dialekti va saqlash mexanizmidan mustaqil bo'lgan ko'p tilli to'liq matnli so'zlarga ajratish hamda qidiruv yadrosi. Uning asosida [mcut](https://crates.io/crates/mcut) xitoy va aralash tillardagi matnlarni so'zlarga ajratish uchun ishlatiladi, [lexf](https://crates.io/crates/lexf) esa so'z shakllarini normalizatsiya qilish uchun qo'llaniladi; natijalar `core/expr`, `engine/fts` hamda Valkey'ning to'liq matnli qidiruv moduli tomonidan umumiy foydalaniladi.

## Asosiy funksiyalar

- Birlashtirilgan `TsConfig`（tilni avtomatik aniqlash, soddalashtirilgan va an'anaviy xitoy tillari, shuningdek ingliz, fransuz, nemis, ispan, rus, arab, ibroniy, yapon va koreys tillarini qo'llab-quvvatlaydi）
- `TsVector` ni shakllantirish va serializatsiya qilish（1-dan boshlanadigan so'z pozitsiyalari ma'lumotlarini saqlab qoladi, bu esa `<->` va `<N>` operatorlari orqali ibora yaqinligi bo'yicha qidiruvni qo'llab-quvvatlaydi）
- `TsQuery` ni tahlil qilish va bajarish（prefiks mosligi, vazn asosida filtrash, bulev va ibora operatorlari, shuningdek `ts_rank` moslik reytingi）
