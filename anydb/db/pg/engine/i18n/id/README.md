# anydb_pg_engine

Mesin PostgreSQL 19 in-proses. Ia merangkai direktori, sesi, DDL, DML, rutin, status lapisan kedua, dan replikasi logis menjadi modul statis yang dapat digerakkan oleh server protokol wire.

## Masalah yang dipecahkan

Tumpukan eksekusi PostgreSQL jauh lebih besar daripada protokol wire itu sendiri. Mencampur mesin dan server protokol dalam satu paket lapisan aplikasi akan memaksa mesin lain menautkan parser dan eksekutor ini, sekaligus membuat lapisan aplikasi membengkak hingga sulit ditinjau.

Crate ini hanya mempertahankan bagian mesin PostgreSQL:

- Persistensi direktori, direktori tenant, dan cache deskriptor
- Rangkaian lengkap eksekusi sesi: `parser -> plan -> exec -> sysview -> gen`
- DDL, DML, partisi, indeks, trigger, dan rutin PL/pgSQL
- Status lapisan kedua (HNSW, GIN, pencarian teks penuh, spill)
- Replikasi logis dua arah dan host ekstensi plugin

Keyspace yang independen dari protokol, langganan perubahan direktori, GC, dan konfigurasi berasal dari [`anydb_runtime`](https://crates.io/crates/anydb_runtime); server protokol wire berasal dari `anydb_pg_server`.

## Cara penggunaan

```rust
use anydb_engine_spi::EngineModuleSpi;
use anydb_pg_engine::PgModule;

assert_eq!(PgModule::KIND, anydb_base::EngineKind::Pg);
```

`PgModule` mengikat autentikasi tenant yang sebenarnya, replikasi masuk, keluaran `pgoutput`, dan jenis server protokol wire; lapisan aplikasi dapat langsung mendaftarkannya tanpa perlu implementasi placeholder.

## Fitur

- Fitur kosong: inti mesin
- `mock`: mengaktifkan emulator TiKV/PD in-proses untuk pengujian dan debugging standalone
- `pg_abi`: menautkan host ekstensi C native
- `builtin_all` dan fitur ekstensi individual (`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`): mengaktifkan ekstensi bawaan

`mock` tidak akan disertakan dalam build rilis.
