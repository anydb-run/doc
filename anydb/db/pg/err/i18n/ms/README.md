# anydb_pg_err

Maklumat diagnostik PostgreSQL 19, direktori SQLSTATE, serta metadata jenis kongsi dan fungsi terbina dalam di bawah `db/pg/*`.

## Struktur modul

- `pg_err`: `PgDiag` ialah muatan diagnostik untuk sambungan PostgreSQL, yang dikenali sebagai `anydb_base::SqlDiag` yang dikongsi.
- `pg_err_gen`: Pemalar SQLSTATE, nama keadaan, dan templat mesej yang dijana; menyediakan `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition`, dan `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` menyelenggara OID dan OID tatasusunan daripada `pg_type`, menjadi sumber tunggal bagi penomboran jenis PostgreSQL untuk seluruh ruang kerja.
- `pg_type`: `PgTypeMeta` menyediakan secara seragam `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray`, dan `typelem` bagi setiap jenis, di samping pemetaan nama jenis lanjutan dan penghuraian nama jenis.
- `builtin`: Daftar penuh nama fungsi terbina dalam, dikongsi oleh pengikat, penghurai songsang, dan kamus `pg_proc`.

## Ciri

Secara lalai, tiada ciri yang diaktifkan. `errmsg-lookup` hanya diaktifkan apabila alat atau ujian memerlukan carian songsang templat mesej PostgreSQL melalui SQLSTATE; imej pengeluaran tidak menyertakan jadual ini secara lalai:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metadata jenis

`OidMap` dan `PgTypeMeta` dikongsi oleh `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql`, dan `db/pg/sysview`. Nilai `typlen` dalam baris direktori `pg_type` dan deskripsi baris, serta pengisytiharan jenis lanjutan bagi replikasi logik, semuanya diperoleh dari sini untuk mengelakkan setiap lapisan menyelenggara jadual nilai secara berasingan.

Jenis lanjutan termasuk `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, dan `clob`. OID bagi skalar dan tatasusunan satu dimensi kedua-duanya terletak dalam julat terpelihara selepas `OidMap::EXT_BASE`.
