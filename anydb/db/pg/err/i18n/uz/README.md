# anydb_pg_err

PostgreSQL 19 diagnostika ma'lumotlari, SQLSTATE katalogi, hamda `db/pg/*` ostidagi umumiy turlar va ichki funksiya metama'lumotlari.

## Modul tuzilishi

- `pg_err`: `PgDiag` — PostgreSQL ulanishining diagnostika yuklamasi, umumiy `anydb_base::SqlDiag` aliasi bilan ham taniladi.
- `pg_err_gen`: yaratilgan SQLSTATE konstantalari, shart nomlari va xabar shablonlari; `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` va `lookup_errmsg_sqlstate` taqdim etiladi.
- `oid`: `OidMap` `pg_type` dan olingan OID va massiv OIDlarini saqlab turadi va butun ish maydonida PostgreSQL tur raqamlari uchun yagona manba hisoblanadi.
- `pg_type`: `PgTypeMeta` har bir tur uchun `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` va `typelem` qiymatlarini yagona shaklda taqdim etadi, shuningdek kengaytirilgan tur nomlari moslamasi va tur nomlarini tahlil qilish imkonini beradi.
- `builtin`: ichki funksiya nomlarining to'liq reyestri; u binder, deparser va `pg_proc` lug'ati tomonidan umumiy foydalaniladi.

## Imkoniyatlar

Standart holda hech qanday imkoniyat yoqilmaydi. `errmsg-lookup` faqat vosita yoki test SQLSTATE orqali PostgreSQL xabar shablonlarini teskari qidirishni talab qilganda yoqiladi; ishlab chiqarish imijida standart holda ushbu jadval o'z ichiga olmaydi:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Tur metadatasi

`OidMap` va `PgTypeMeta` `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` va `db/pg/sysview` tomonidan umumiy foydalaniladi. `pg_type` katalogidagi satrlar va satr tavsiflaridagi `typlen` qiymatlari, shuningdek mantiqiy nusxalashdagi kengaytirilgan tur deklaratsiyalari aynan shu yerdan olinadi, shu tariqa har bir qatlam sonli jadvalni alohida yuritishiga hojat qolmaydi.

Kengaytirilgan turlarga `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` va `clob` kiradi. Skalyar va bir o'lchovli massivlarning OIDlari `OidMap::EXT_BASE` dan keyingi zaxira diapazonida joylashgan.
