# anydb_pg_err

PostgreSQL 19 diagnostikasi, SQLSTATE katalogi hamda `db/pg/*` ostidagi umumiy tur va o'rnatilgan funksiyalar metadatasi.

## Modul tuzilishi

- `pg_err`: `PgDiag` PostgreSQL ulanishlari uchun diagnostik yuk bo'lib, umumiy `anydb_base::SqlDiag` ga alias qilingan.
- `pg_err_gen`: Generatsiya qilingan SQLSTATE konstantalari, shart nomlari va xabar shablonlari; `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` hamda `lookup_errmsg_sqlstate` funksiyalarini ochadi.
- `oid`: `OidMap` `pg_type` dan olingan OIDlar va massiv OIDlarini saqlaydi hamda butun ish maydoni bo'ylab PostgreSQL tur raqamlarining yagona manbai bo'lib xizmat qiladi.
- `pg_type`: `PgTypeMeta` har bir tur uchun `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` va `typelem` qiymatlarini bir xil tarzda taqdim etadi, shuningdek, kengaytirilgan tur nomlari moslashuvlari va tur nomlarini aniqlash imkonini beradi.
- `builtin`: O'rnatilgan funksiyalar nomlarining to'liq reestri bo'lib, binder, deparser va `pg_proc` lug'ati tomonidan umumiy ishlatiladi.

## Imkoniyatlar

Standart holatda hech qanday imkoniyat yoqilmagan. `errmsg-lookup` faqat vosita yoki test PostgreSQL xabar shablonlarini SQLSTATE orqali teskari qidirishni talab qilganda yoqiladi; ishlab chiqarish tasvirlari bu jadvalni standart holatda o'z ichiga olmaydi:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Tur metadatasi

`OidMap` va `PgTypeMeta` `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` hamda `db/pg/sysview` tomonidan umumiy ishlatiladi. `pg_type` katalogi qatorlaridagi va qator tavsiflaridagi `typlen` qiymatlari, shuningdek, mantiqiy replikatsiya uchun kengaytirilgan tur e'lonlari butunlay shu manbadan olinadi, har bir qatlam o'z raqamli jadvalini saqlashdan qochish uchun.

Kengaytirilgan turlar `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` hamda `clob` turlarini o'z ichiga oladi. Skalyarlar va bir o'lchovli massivlar uchun OIDlar `OidMap::EXT_BASE` dan keyingi zaxirlangan diapazon ichida joylashgan.
