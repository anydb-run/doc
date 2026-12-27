# anydb

`anydb` adalah paket antarmuka perakitan mesin dan protokol tertanam AnyDB: di atas `anydb_runtime`, `anydb_pg_engine`, dan `anydb_pg_server`, paket ini menyediakan pendaftaran modul `PgModule` dengan pengalokasian statis murni serta perakitan layanan protokol `PgProtocolServer`, yang digunakan bersama oleh daemon `anydb_srv` dan pemanggil dalam proses.

Ruang kunci lima tampilan yang independen dari protokol, katalog bidang kendali, langganan invalidasi CDC, penagihan, dan koordinasi titik aman GC ditangani oleh `anydb_runtime` (`CoreClusterRuntime`, `CoreKeyspaceSet`, `AnyDbConfig`); konteks mesin PostgreSQL 19, sesi SQL, dan backend replikasi logis ditangani oleh `anydb_pg_engine` (`EngineCtx`, `SessionHandle`, `EmbedSqlSession`, `EmbedReplBackend`, `PgOrgAuth`, `KvOpener`, `AnyDbBuilder`, `AnyDbInstance`), dengan akses penyimpanan yang terhubung secara seragam melalui antarmuka statis `anydb_spi_kv::KvStore`.

## Perakitan modul dan protokol

```rust
use std::{net::SocketAddr, rc::Rc};

use anydb::{
  PgModule, PgProtocolServer, module_addr, module_desc, open_protocol_server, server_module_set,
};
use anydb_pg_engine::{AnyDbConfig, EngineCtx, cdc_feed::BackgroundCdcFeed};
use anydb_pg_net::NetCfg;
use anydb_pg_server::ServerCfg;
use anydb_spi_kv::KvStore;

fn build_pg_server<B: KvStore + Clone + 'static>(
  store: B,
  base_addr: SocketAddr,
) -> Result<(SocketAddr, PgProtocolServer<B, BackgroundCdcFeed>), Box<dyn core::error::Error>> {
  let desc = module_desc::<PgModule>();
  let listen_addr = module_addr(base_addr, desc);
  let _modules = server_module_set();

  let engine = Rc::new(EngineCtx::from_backend(store, &AnyDbConfig::default())?);
  let srv = open_protocol_server::<B, BackgroundCdcFeed>(
    engine,
    None,
    ServerCfg::default(),
    NetCfg::default(),
  )?;
  Ok((listen_addr, srv))
}
```

## Ekspor inti

- `PgModule`: deskripsi modul protokol PostgreSQL dari `anydb_pg_engine`, dengan port default `5432` dan sufiks ruang kunci `"pg"`.
- `EngineModuleDesc`: berisi `engine: EngineId`, `default_port: u16`, dan `keyspace_suffix: &'static str`, diproyeksikan oleh `module_desc::<M>()` dan dienumerasi dalam `module_li()` untuk modul yang diaktifkan pada kompilasi saat ini.
- `module_addr`: menghasilkan alamat pendengaran modul berdasarkan IP dari alamat pendengaran `base` yang diberikan dan `EngineModuleDesc::default_port`.
- `PgProtocolServer<B, C = BackgroundCdcFeed>`: tipe layanan protokol dengan pengalokasian statis berdasarkan `PgHandler<EmbedSqlSession<B>, PgReplService<EmbedReplBackend<B, C>>, PgOrgAuth<B>, EmbedClusterHook<B, C>, KvOpener<B, C>>`, mengimplementasikan `anydb_spi_net::ProtocolServerSpi`.
- `open_protocol_server`: merakit `PgProtocolServer<B, C>` dari `Rc<EngineCtx<B>>`, tenant default opsional `default_org`, `ServerCfg`, dan `NetCfg`.
- `server_module_set`: membangun `ServerModuleSet` statis saat kompilasi yang berisi `PgModule`.

## Sakelar fitur

Paket ini saat ini hanya mengekspos sakelar ekstensi bawaan PostgreSQL dan ABI (default diaktifkan `default = ["builtin_all", "pg_abi"]`):

- `builtin_all`: mengaktifkan sekaligus `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`, `pgext`.
- `pg_abi`: meneruskan pengaktifan `anydb_pg_engine/pg_abi`.

## Arsitektur konfigurasi dan penyimpanan

Konfigurasi tertanam dan runtime `AnyDbConfig` didefinisikan oleh `anydb_runtime` (serta diekspor ulang oleh `anydb_pg_engine`), mencakup direktori data lokal `data_dir`, endpoint peer multi-node `peer_endpoint_li`, prefiks ruang kunci `keyspace`, perencanaan inti `worker_core_cnt` / `pin_cpu_li`, memori operator `work_mem` dan jendela paging `paging_min` / `paging_max`, templat timeout default `default_org_timeout`, cache AutoID `autoid`, `on_conflict_defer_autoid`, kebijakan pendengaran TLS (`tls_mode` / `tls_cert` / `tls_key` / `plain_listen` / `tls_listen`), serta parameter penulisan metrik `usage_flush_interval_ms` / `usage_hourly_retention_day`.

Semua tampilan ruang kunci dan baca-tulis transaksi diakses melalui generalisasi statis `anydb_spi_kv::KvStore`:

- Dalam daemon produksi, adaptasi `KvStore` diimplementasikan oleh `anydb_srv` melalui sewa shard dan jalur penyimpanan objek (`ShardMgr` + `KvRpcClient` + `ObjStore`);
- Dalam pengujian dan verifikasi tertanam, instans penyimpanan yang mengimplementasikan `KvStore` (seperti `anydb_mock_kv::spi::ScopedMemKvStore`) dapat langsung diteruskan, lalu digunakan bersama `EngineCtx::from_backend`, `SessionHandle`, atau `AnyDbBuilder` untuk membangun topologi satu inti atau banyak inti.

Batasan konfigurasi penting:

- `default_org_timeout` hanya berfungsi sebagai templat default saat membuat tenant dengan `CREATE ORG`, nilai default `0` berarti tidak dibatasi; timeout efektif sesi mengambil nilai terkecil di antara konfigurasi non-nol pada empat lapisan: tenant, database, peran, dan sesi.
- `tls_mode` default-nya `TlsMode::Disabled`; mengonfigurasi pasangan sertifikat `tls_cert` / `tls_key` saja tidak akan mengaktifkan TLS secara otomatis, `TlsMode::Require` harus menyediakan sertifikat dan kunci privat sekaligus.
- `worker_core_cnt` harus lebih besar dari atau sama dengan `1`, `paging_min` tidak boleh melebihi `paging_max`.
