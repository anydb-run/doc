# anydb_pg_err

PostgreSQL 19 diagnostikasi, SQLSTATE katalogi hamda `db/pg/*` tomonidan ulashiladigan tur va ichki funksiyalar metama’lumotlari.

## Modul tuzilishi

- `pg_err`: `PgDiag` — PostgreSQL protokoli diagnostika yuklamasi bo‘lib, u ulashilgan `anydb_base::SqlDiag` ga aliasdir.
- `pg_err_gen`: yaratilgan SQLSTATE konstantalari, shart nomlari va xabar shablonlari bo‘lib, tashqariga `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` va `lookup_errmsg_sqlstate` ni taqdim etadi.
- `oid`: `OidMap` `pg_type` ning OID lari va massiv OID larini yuritadi hamda butun ish maydoni uchun PostgreSQL tur raqamlarining yagona manbai hisoblanadi.
- `pg_type`: `PgTypeMeta` har bir tur uchun `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` va `typelem` qiymatlarini yagona tarzda beradi, shuningdek, kengaytirilgan tur nomlarini xaritalash va tur nomlarini tahlil qilish imkonini taqdim etadi.
- `builtin`: ichki funksiya nomlarining umumiy ro‘yxati bo‘lib, undan bog‘lovchi, teskari tahlil qiluvchi va `pg_proc` lug‘ati birgalikda qidiruv uchun foydalanadi.

## Xususiyatlar

Standart xususiyatlar bo‘sh. `errmsg-lookup` faqat vositalar yoki testlar SQLSTATE bo‘yicha PostgreSQL xabar shablonlarini qayta qidirishi zarur bo‘lgandagina yoqiladi; ishlab chiqarish obrazlarida bu jadval standart bo‘yicha kiritilmaydi:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Tur metama’lumotlari

`OidMap` va `PgTypeMeta` dan `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` hamda `db/pg/sysview` birgalikda foydalanadi. `pg_type` katalogi qatorlari, qator tavsiflaridagi `typlen` qiymatlari va mantiqiy replikatsiyadagi kengaytirilgan tur e’lonlari qiymatlarni shu yerdan oladi, bu esa har bir qatlamning raqamlar jadvalini alohida yuritishining oldini oladi.

Kengaytirilgan turlar `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` va `clob` ni qamrab oladi; skalyar va bir o‘lchovli massivlarning OID lari `OidMap::EXT_BASE` dan keyingi zaxiralangan oraliqqa to‘g‘ri keladi.
