# anydb_pg_engine

Mesin PostgreSQL 19 dalam proses. Merakit katalog, sesi, DDL, DML, rutin, status tingkat kedua, dan replikasi logis ke dalam modul statis yang digerakkan oleh server protokol kabel.

## Masalah yang Diatasi

Tumpukan eksekusi PostgreSQL jauh lebih besar daripada protokol kabel itu sendiri. Mencampurkan mesin dan server protokol ke dalam satu crate lapisan aplikasi memaksa mesin lain untuk menautkan parser dan eksekutor ini, serta membuat lapisan aplikasi membengkak hingga sulit diaudit.

Crate ini hanya mempertahankan bagian mesin PostgreSQL:

- Persistensi katalog, katalog org, dan cache deskriptor
- Ekskusi sesi: alur lengkap `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, partisi, indeks, trigger, dan rutin PL/pgSQL
- Status tingkat kedua (HNSW, GIN, pencarian teks lengkap, spill)
- Replikasi logis dua arah dan host ekstensi plugin

Keyspace yang agnostik-protokol, langganan perubahan katalog, GC, dan konfigurasi berasal dari [`anydb_runtime`](https://crates.io/crates/anydb_runtime); server protokol kabel berasal dari `anydb_pg_server`.

## Penggunaan

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` menghubungkan autentikasi org nyata, replikasi masuk, keluaran `pgoutput`, dan jenis server protokol kabel; lapisan aplikasi mendaftarkannya secara langsung—tidak diperlukan stub placeholder.

## Fitur

- Tidak ada fitur yang diaktifkan: inti mesin
- `mock`: mengaktifkan simulator TiKV/PD dalam proses untuk pengujian dan debugging node tunggal
- `pg_abi`: menautkan host ekstensi C asli
- `builtin_all` dan fitur ekstensi individual (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): mengaktifkan ekstensi bawaan

`mock` dikecualikan dari build rilis.
