# anydb_pg_err

Diagnosis PostgreSQL 19, direktori SQLSTATE, serta metadata tipe dan fungsi bawaan yang dibagikan di `db/pg/*`.

## Struktur modul

- `pg_err`: `PgDiag` adalah muatan diagnosis jalur PostgreSQL, dengan alias ke `anydb_base::SqlDiag` yang dibagikan.
- `pg_err_gen`: Menghasilkan konstanta SQLSTATE, nama kondisi, dan templat pesan; mengekspos `SQLSTATE_*`, `lookup_sqlstate`, `lookup_condition`, serta `lookup_errmsg_sqlstate`.
- `oid`: `OidMap` mengelola OID dari `pg_type` dan OID larik, serta menjadi satu-satunya sumber penomoran tipe PostgreSQL untuk seluruh area kerja.
- `pg_type`: `PgTypeMeta` secara terpadu menyediakan `oid`, `typname`, `typlen`, `typalign`, `typbyval`, `typarray`, dan `typelem` untuk setiap tipe, sekaligus menyediakan pemetaan nama tipe ekstensi dan resolusi nama tipe.
- `builtin`: Daftar lengkap nama fungsi bawaan yang dapat dicari bersama oleh pengikat, pengurai balik, dan kamus `pg_proc`.

## Fitur

Fitur bawaan kosong. `errmsg-lookup` hanya diaktifkan ketika alat atau pengujian perlu mencari balik templat pesan PostgreSQL berdasarkan SQLSTATE; citra produksi secara default tidak menyertakan tabel ini:

```text
cargo test -p anydb_pg_err --features errmsg-lookup
```

## Metadata tipe

`OidMap` dan `PgTypeMeta` digunakan bersama oleh `db/pg/proto`, `db/pg/repl`, `db/pg/binder`, `db/pg/deparse`, `db/pg/plpgsql`, dan `db/pg/sysview`. Baris direktori `pg_type`, `typlen` dalam deskripsi baris, serta deklarasi tipe ekstensi untuk replikasi logis semuanya mengambil nilai dari sini, sehingga setiap lapisan tidak perlu memelihara tabel numerik secara terpisah.

Tipe ekstensi mencakup `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`, `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, dan `clob`. OID untuk skalar dan larik satu dimensi semuanya berada dalam rentang cadangan setelah `OidMap::EXT_BASE`.
