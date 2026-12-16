# anydb_pg_engine

Enjin PostgreSQL 19 dalam proses. Ia menggabungkan katalog, sesi, DDL, DML, rutin, keadaan peringkat kedua, dan replikasi logik ke dalam satu modul statik yang dipacu oleh pelayan protokol wayar.

## Masalah yang Diselesaikannya

Timbunan pelaksanaan PostgreSQL jauh lebih besar daripada protokol wayar itu sendiri. Menggabungkan enjin dan pelayan protokol ke dalam satu peti lapisan aplikasi memaksa enjin lain memautkan pengurai dan pelaksana ini, lalu mengembangkan lapisan aplikasi sehingga sukar diaudit.

Peti ini hanya mengekalkan bahagian enjin PostgreSQL:

- Pemerkasaan katalog, katalog organisasi, dan sandaran cache deskriptor
- Pelaksanaan sesi: keseluruhan saluran paip `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, pembahagian, indeks, pencetus, dan rutin PL/pgSQL
- Keadaan peringkat kedua (HNSW, GIN, carian teks penuh, limpahan)
- Replikasi logik dua hala dan hos sambungan pemalam

Keyspace tidak bergantung protokol, langganan perubahan katalog, GC, dan konfigurasi datang daripada [`anydb_runtime`](https://crates.io/crates/anydb_runtime); pelayan protokol wayar datang daripada `anydb_pg_server`.

## Penggunaan

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` menyambungkan pengesahan organisasi sebenar, replikasi masuk, `pgoutput` keluar, dan jenis pelayan protokol wayar; lapisan aplikasi mendaftarkannya secara langsung—tiada stub penanda tempat diperlukan.

## Ciri-ciri

- Tiada ciri diaktifkan: teras enjin
- `mock`: mengaktifkan simulator TiKV/PD dalam proses untuk pengujian dan penyahpepijatan nod tunggal
- `pg_abi`: memautkan hos sambungan C asli
- `builtin_all` dan ciri sambungan individu (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): mengaktifkan sambungan terbina dalam

`mock` dikecualikan daripada binaan keluaran.
