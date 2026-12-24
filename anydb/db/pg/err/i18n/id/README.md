# anydb_pg_err

Informasi diagnostik PostgreSQL 19, katalog SQLSTATE, serta metadata tipe bersama dan fungsi bawaan di bawah `db/pg/*`.

## Struktur modul

- `pg_err`: `PgDiag` adalah payload diagnostik koneksi PostgreSQL, yang menjadi alias dari `anydb_base::SqlDiag` bersama.
- `pg_err_gen`: Konstanta SQLSTATE, nama kondisi, dan template pesan yang dihasilkan; menyediakan `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition`, dan `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` memelihara OID dan OID array dari `pg_type`, sebagai sumber tunggal penomoran tipe PostgreSQL di seluruh workspace.
- `pg_type`: `PgTypeMeta` secara terpadu menyediakan `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray`, dan `typelem` untuk setiap tipe, sekaligus menyediakan pemetaan nama tipe ekstensi dan resolusi nama tipe.
- `builtin`: Registri lengkap nama fungsi bawaan, digunakan bersama oleh binder, deparser, dan kamus `pg_proc`.

## Fitur

Tidak ada fitur yang diaktifkan secara default. `errmsg-lookup` hanya diaktifkan ketika tool atau pengujian perlu mencarikan template pesan PostgreSQL secara terbalik melalui SQLSTATE; image produksi secara default tidak menyertakan tabel ini:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metadata tipe

`OidMap` dan `PgTypeMeta` digunakan bersama oleh `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql`, dan `db/pg/sysview`. Nilai `typlen` pada baris katalog dan deskripsi baris `pg_type`, serta deklarasi tipe ekstensi untuk replikasi logika, semuanya berasal dari sini, untuk menghindari setiap lapisan memelihara tabel numerik secara terpisah.

Tipe ekstensi mencakup `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, dan `clob`. OID untuk skalar dan array satu dimensi semuanya berada dalam ruang cadangan setelah `OidMap::EXT_BASE`.
