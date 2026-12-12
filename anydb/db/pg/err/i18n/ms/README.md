# anydb_pg_err

Diagnostik PostgreSQL 19, direktori SQLSTATE, serta metadata jenis dan fungsi terbina dalam `db/pg/*` yang dikongsi.

## Struktur modul

- `pg_err`: `PgDiag` ialah muatan diagnostik saluran PostgreSQL, dengan nama samaran kepada `anydb_base::SqlDiag` yang dikongsi.
- `pg_err_gen`: Menjana pemalar SQLSTATE, nama keadaan, dan templat mesej, serta mendedahkan `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition`, dan `lookup_errmsg_sqlstate` kepada luaran.
- `oid`: `OidMap` menyelenggara OID `pg_type` dan OID tatasusunan, dan merupakan sumber tunggal bagi nombor jenis PostgreSQL untuk seluruh ruang kerja.
- `pg_type`: `PgTypeMeta` menyediakan secara seragam `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray`, dan `typelem` bagi setiap jenis, di samping menyediakan pemetaan nama jenis lanjutan dan penghuraian nama jenis.
- `builtin`: Senarai lengkap nama fungsi terbina dalam, untuk pertanyaan bersama oleh pengikat, penghurai songsang, dan kamus `pg_proc`.

## Ciri

Ciri lalai adalah kosong. `errmsg-lookup` hanya diaktifkan apabila alat atau ujian perlu mencari templat mesej PostgreSQL secara songsang berdasarkan SQLSTATE; imej pengeluaran tidak menyertakan jadual ini secara lalai:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metadata jenis

`OidMap` dan `PgTypeMeta` dikongsi oleh `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql`, dan `db/pg/sysview`. Baris direktori `pg_type`, `typlen` dalam perihalan baris, serta pengumuman jenis lanjutan bagi replikasi logik semuanya mengambil nilai dari sini, bagi mengelakkan setiap lapisan menyelenggara jadual nombornya sendiri.

Jenis lanjutan meliputi `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, dan `clob`; OID bagi skalar dan tatasusunan satu dimensi semuanya terletak dalam julat terpelihara selepas `OidMap::EXT_BASE`.
