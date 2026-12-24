# anydb_pg_err

ข้อมูลการวินิจฉัย PostgreSQL 19, SQLSTATE catalog และ metadata ของ shared types และ built-in functions ภายใต้ `db/pg/*`.

## โครงสร้างโมดูล

- `pg_err`: `PgDiag` คือ diagnostic payload ของ connection PostgreSQL เป็น alias ของ `anydb_base::SqlDiag` ที่ใช้ร่วมกัน.
- `pg_err_gen`: SQLSTATE constants, condition names และ message templates ที่ generate ขึ้น; ให้ `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition` และ `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` บำรุงรักษา OID และ array OIDs จาก `pg_type` ทำหน้าที่เป็นแหล่งอ้างอิงเดียวของ PostgreSQL type numbers ใน workspace ทั้งหมด.
- `pg_type`: `PgTypeMeta` ให้ข้อมูลของ type แต่ละชนิดอย่างรวมศูนย์ ได้แก่ `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray` และ `typelem` พร้อม mapping ชื่อ extended types และการ resolve ชื่อ type.
- `builtin`: registry เต็มของชื่อ built-in functions ใช้ร่วมกันโดย binder, deparser และ `pg_proc` dictionary.

## ฟีเจอร์

ไม่ enable ฟีเจอร์ใด ๆ โดยค่าเริ่มต้น `errmsg-lookup` จะถูก enable เฉพาะเมื่อ tools หรือ tests ต้องค้น PostgreSQL message templates ผ่าน SQLSTATE ในทิศทางกลับ; production image ไม่รวมตารางนี้โดยค่าเริ่มต้น:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## เมทาดาตาของชนิดข้อมูล

`OidMap` และ `PgTypeMeta` ถูกใช้ร่วมกันโดย `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql` และ `db/pg/sysview` ค่า `typlen` ใน catalog rows ของ `pg_type` และ row descriptions รวมถึง extended type declarations สำหรับ logical replication ล้วนมาจากจุดนี้ เพื่อไม่ให้แต่ละ layer รักษา numeric tables ของตัวเอง.

Extended types ได้แก่ `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` และ `clob` OIDs ของ scalars และ one-dimensional arrays ทั้งหมดอยู่ใน reserved range หลัง `OidMap::EXT_BASE`.
