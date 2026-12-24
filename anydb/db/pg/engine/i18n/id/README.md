# anydb_pg_engine

Mesin PostgreSQL 19 tertanam. Mesin ini mengintegrasikan direktori, sesi, DDL, DML, rutin, status sekunder, dan replikasi logis menjadi satu modul statis yang digerakkan oleh server protokol baris.

## Masalah yang diatasi

Tumpukan eksekusi PostgreSQL jauh lebih besar daripada protokol baris itu sendiri. Mencampurkan mesin dengan server protokol ke dalam crate lapisan aplikasi yang sama akan memaksa mesin lain juga menautkan parser dan eksekutor ini, sehingga lapisan aplikasi terus membengkak dan sulit diaudit.

Crate ini hanya mempertahankan bagian mesin PostgreSQL:

- Persistensi direktori, pengorganisasian direktori, dan cache deskriptor
- Eksekusi sesi: alur kerja lengkap `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, partisi, indeks, pemicu, serta rutin PL/pgSQL
- Status sekunder (HNSW, GIN, pencarian teks penuh, spill)
- Replikasi logis dua arah dan host ekstensi plugin

Keyspace yang independen dari protokol, langganan perubahan direktori, GC, dan konfigurasi berasal dari [`anydb_runtime`](https://crates.io/crates/anydb_runtime); server protokol baris berasal dari `anydb_pg_server`.

## Penggunaan

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` terhubung ke autentikasi organisasi yang sesungguhnya, replikasi masuk, keluaran `pgoutput`, serta jenis server protokol baris; lapisan aplikasi dapat langsung mendaftar—tanpa perlu kode penyangga.

## Fitur

- Tanpa fitur yang diaktifkan: inti mesin
- `mock`: mengaktifkan emulator TiKV/PD tertanam untuk pengujian dan penelusuran node tunggal
- `pg_abi`: menautkan host ekstensi C asli
- `builtin_all` serta berbagai fitur ekstensi terpisah (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): mengaktifkan ekstensi bawaan

`mock` dikecualikan dalam build rilis.
