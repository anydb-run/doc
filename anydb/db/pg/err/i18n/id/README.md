# anydb_pg_err

Diagnostik PostgreSQL 19, direktori SQLSTATE, dan metadata tipe serta fungsi bawaan bersama di bawah `db/pg/*`.

## Struktur modul

- `pg_err`: `PgDiag` adalah muatan diagnostik untuk koneksi PostgreSQL, yang disamakan dengan `anydb_base::SqlDiag` bersama.
- `pg_err_gen`: Konstanta SQLSTATE, nama kondisi, dan templat pesan yang dihasilkan; menyediakan `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition`, dan `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` mengelola OID dan OID array dari `pg_type`, menjadi satu-satunya sumber nomor tipe PostgreSQL di seluruh ruang kerja.
- `pg_type`: `PgTypeMeta` secara seragam menyediakan `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray`, dan `typelem` untuk setiap tipe, sekaligus menawarkan pemetaan nama tipe ekstensi dan resolusi nama tipe.
- `builtin`: Registri lengkap nama fungsi bawaan, digunakan bersama oleh binder, deparser, dan kamus `pg_proc`.

## Fitur

Tidak ada fitur yang diaktifkan secara default. `errmsg-lookup` hanya diaktifkan ketika suatu alat atau pengujian perlu mencari balik templat pesan PostgreSQL berdasarkan SQLSTATE; citra produksi tidak menyertakan tabel ini secara default:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metadata tipe

`OidMap` dan `PgTypeMeta` digunakan bersama oleh `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql`, dan `db/pg/sysview`. Nilai `typlen` dalam baris direktori `pg_type` dan deskripsi baris, serta pengumuman tipe ekstensi untuk replikasi logis, semuanya bersumber dari sini agar setiap lapisan tidak perlu mengelola tabel numeriknya sendiri.

Tipe ekstensi mencakup `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, dan `clob`. OID untuk skalar maupun array satu dimensi berada dalam rentang cadangan setelah `OidMap::EXT_BASE`.
