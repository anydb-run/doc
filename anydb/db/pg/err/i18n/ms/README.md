# anydb_pg_err

Diagnostik PostgreSQL 19, direktori SQLSTATE, serta metadata jenis dan fungsi terbina dalam yang dikongsi di bawah `db/pg/*`.

## Struktur modul

- `pg_err`: `PgDiag` ialah muatan diagnostik bagi sambungan PostgreSQL, yang disamakan dengan `anydb_base::SqlDiag` yang dikongsi.
- `pg_err_gen`: Pemalar SQLSTATE, nama keadaan, dan templat mesej yang dijana; mendedahkan `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition`, dan `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` mengekalkan OID dan OID tatasusunan daripada `pg_type`, berfungsi sebagai sumber tunggal bagi nombor jenis PostgreSQL di seluruh ruang kerja.
- `pg_type`: `PgTypeMeta` menyediakan secara seragam `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray`, dan `typelem` bagi setiap jenis, sambil juga menawarkan pemetaan nama jenis sambungan dan penyelesaian nama jenis.
- `builtin`: Daftar lengkap nama fungsi terbina dalam, yang dikongsi oleh pengikat, penyahhurai, dan kamus `pg_proc`.

## Ciri-ciri

Tiada ciri diaktifkan secara lalai. `errmsg-lookup` hanya diaktifkan apabila suatu alat atau ujian perlu melakukan carian terbalik templat mesej PostgreSQL berdasarkan SQLSTATE; imej pengeluaran tidak menyertakan jadual ini secara lalai:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metadata jenis

`OidMap` dan `PgTypeMeta` dikongsi oleh `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql`, dan `db/pg/sysview`. Nilai `typlen` dalam baris direktori `pg_type` dan perihalan baris, serta pengumuman jenis sambungan untuk replikasi logik, semuanya diperoleh daripada sini bagi mengelakkan setiap lapisan mengekalkan jadual numeriknya sendiri.

Jenis sambungan merangkumi `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, dan `clob`. OID bagi kedua-dua skalar dan tatasusunan satu dimensi terletak dalam julat terpelihara selepas `OidMap::EXT_BASE`.
