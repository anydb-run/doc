# anydb_fts_core

Muayyan SQL dialektlari va saqlash mexanizmlaridan mustaqil koʻp tilli toʻliq matnli tokenizatsiya va qidiruv yadrosi. Ichki tuzilishida xitoycha va aralash tillardagi matnlarni tokenizatsiya qilish uchun [mcut](https://crates.io/crates/mcut), morfologik normallashtirish uchun esa [lexf](https://crates.io/crates/lexf) dan foydalanadi va `core/expr`, `engine/fts` hamda Valkey toʻliq matnli qidiruv moduli tomonidan birgalikda ishlatiladi.

## Asosiy imkoniyatlar

- Birlashtirilgan `TsConfig` (tilni avtomatik aniqlash, Soddalashtirilgan/Anʼanaviy xitoy tillari hamda ingliz, fransuz, nemis, ispan, rus, arab, ivrit, yapon va koreys tillarini qoʻllab-quvvatlaydi)
- `TsVector` ni tuzish va serializatsiya qilish (`<->` va `<N>` ibora yaqinligi asosida qidiruvni qoʻllab-quvvatlash uchun atamalar 1-dan boshlanadigan pozitsiyalarini saqlab qoladi)
- `TsQuery` ni tahlil qilish va baholash (prefiks mosligi, vazn asosida saralash, Boolean va ibora operatorlari hamda `ts_rank` moslik reytingi)
