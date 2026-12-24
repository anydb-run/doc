# anydb_pg_engine

Enjin PostgreSQL 19 terbenam. Ia menyepadukan direktori, sesi, DDL, DML, rutin, status sekunder dan replikasi logik menjadi satu modul statik yang dipacu oleh pelayan protokol baris.

## Masalah yang diselesaikan

Timbunan pelaksanaan PostgreSQL jauh lebih besar daripada protokol baris itu sendiri. Mencampurkan enjin dengan pelayan protokol ke dalam crate lapisan aplikasi yang sama akan memaksa enjin lain turut memautkan parser dan pelaksana ini, menyebabkan lapisan aplikasi terus membesar dan sukar diaudit.

Crate ini hanya mengekalkan bahagian enjin PostgreSQL:

- Pemasaan direktori, penyusunan direktori dan cache deskriptor
- Pelaksanaan sesi: saluran paip lengkap `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, partisi, indeks, pencetus dan rutin PL/pgSQL
- Status sekunder (HNSW, GIN, carian teks penuh, limpahan)
- Replikasi logik dua hala dan hos sambungan pemalam

Keyspace bebas protokol, langganan perubahan direktori, GC dan konfigurasi berasal daripada [`anydb_runtime`](https://crates.io/crates/anydb_runtime); pelayan protokol baris berasal daripada `anydb_pg_server`.

## Penggunaan

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` menyepadukan pengesahan organisasi sebenar, replikasi masuk, keluaran `pgoutput` dan jenis pelayan protokol baris; lapisan aplikasi boleh mendaftar secara terus——tanpa kod perancah.

## Ciri-ciri

- Tiada ciri diaktifkan: teras enjin
- `mock`: mengaktifkan emulator TiKV/PD terbenam untuk ujian dan nyahpepijat nod tunggal
- `pg_abi`: memautkan hos sambungan C asli
- `builtin_all` dan ciri-ciri sambungan individu (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): mengaktifkan sambungan terbina dalam

`mock` dikecualikan dalam binaan keluaran.
