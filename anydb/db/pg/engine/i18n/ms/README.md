# anydb_pg_engine

Enjin PostgreSQL 19 dalam proses. Ia merapatkan direktori, sesi, DDL, DML, rutin, keadaan lapisan kedua dan replikasi logik menjadi modul statik yang boleh dipacu oleh pelayan protokol baris.

## Masalah yang diselesaikannya

Tindanan pelaksanaan PostgreSQL jauh lebih besar daripada protokol baris itu sendiri. Menggabungkan enjin dengan pelayan protokol ke dalam satu pakej lapisan aplikasi akan memaksa enjin lain untuk memautkan parser dan pelaksana ini, serta menyebabkan lapisan aplikasi mengembang sehingga sukar untuk disemak.

Crate ini hanya mengekalkan bahagian enjin PostgreSQL:

- Pemerkasaan direktori, direktori penyewa dan cache deskriptor
- Laluan penuh pelaksanaan sesi: `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, partisi, indeks, pencetus dan rutin PL/pgSQL
- Keadaan lapisan kedua (HNSW, GIN, carian teks penuh, limpahan)
- Replikasi logik dua hala dan hos sambungan pemalam

Keyspace bebas protokol, langganan perubahan direktori, GC dan konfigurasi datang daripada [`anydb_runtime`](https://crates.io/crates/anydb_runtime); pelayan protokol baris datang daripada `anydb_pg_server`.

## Cara penggunaan

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` mengikat pengesahan penyewa sebenar, replikasi masuk, keluaran `pgoutput` dan jenis pelayan protokol baris; lapisan aplikasi boleh mendaftar secara terus tanpa memerlukan pelaksanaan pemegang tempat.

## Ciri-ciri

- Ciri kosong: enjin itu sendiri
- `mock`: Mengaktifkan simulator TiKV/PD dalam proses untuk ujian dan penyahpepijat peranti tunggal
- `pg_abi`: Memautkan hos sambungan C asli
- `builtin_all` dan ciri sambungan individu (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): Mengaktifkan sambungan terbina dalam

`mock` tidak akan disertakan dalam binaan keluaran.
