# anydb

`anydb` ialah pakej pemasangan enjin terbenam AnyDB dan titik masuk protokol: di atas `anydb_runtime`, `anydb_pg_engine` dan `anydb_pg_server`, ia menyediakan pendaftaran modul `PgModule` dengan peruntukan statik tulen serta pemasangan perkhidmatan protokol `PgProtocolServer`, untuk dikongsi oleh proses daemon `anydb_srv` dan pemanggil dalam proses.

Ruang kunci lima paparan bebas protokol, direktori muka kawalan, langganan CDC yang gagal, pengebilan dan penyelarasan titik selamat GC diuruskan oleh `anydb_runtime` (`CoreClusterRuntime`, `CoreKeyspaceSet`, `AnyDbConfig`); konteks enjin PostgreSQL 19, sesi SQL dan bahagian belakang replikasi logik diuruskan oleh `anydb_pg_engine` (`EngineCtx`, `SessionHandle`, `EmbedSqlSession`, `EmbedReplBackend`, `PgOrgAuth`, `KvOpener`, `AnyDbBuilder`, `AnyDbInstance`), manakala akses storan disepadukan secara seragam melalui antara muka statik `anydb_spi_kv::KvStore`.

## Pemasangan modul dan protokol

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

## Eksport teras

- `PgModule`: deskripsi modul protokol PostgreSQL daripada `anydb_pg_engine`, dengan port lalai `5432` dan akhiran ruang kunci `"pg"`.
- `EngineModuleDesc`: mengandungi `engine: EngineId`, `default_port: u16` dan `keyspace_suffix: &'static str`; ia diproyeksikan oleh `module_desc::<M>()` dan disenaraikan dalam `module_li()` untuk modul yang diaktifkan semasa kompilasi.
- `module_addr`: menjana alamat pendengaran modul berdasarkan IP alamat pendengaran asas `base` yang diberikan dan `EngineModuleDesc::default_port`.
- `PgProtocolServer<B, C = BackgroundCdcFeed>`: jenis perkhidmatan protokol dengan peruntukan statik berasaskan `PgHandler<EmbedSqlSession<B>, PgReplService<EmbedReplBackend<B, C>>, PgOrgAuth<B>, EmbedClusterHook<B, C>, KvOpener<B, C>>`, yang melaksanakan `anydb_spi_net::ProtocolServerSpi`.
- `open_protocol_server`: memasang `PgProtocolServer<B, C>` menggunakan `Rc<EngineCtx<B>>`, tenant lalai pilihan `default_org`, `ServerCfg` dan `NetCfg`.
- `server_module_set`: membina `ServerModuleSet` statik semasa kompilasi yang mengandungi `PgModule`.

## Suis ciri

Pakej ini pada masa ini hanya mendedahkan suis sambungan terbina dalam PostgreSQL dan ABI (lalai diaktifkan `default = ["builtin_all", "pg_abi"]`):

- `builtin_all`: mengaktifkan `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore` dan `pgext` secara serentak.
- `pg_abi`: mengaktifkan `anydb_pg_engine/pg_abi` secara telus.

## Seni bina konfigurasi dan storan

Konfigurasi terbenam dan masa jalan `AnyDbConfig` ditakrifkan oleh `anydb_runtime` (dan dieksport semula oleh `anydb_pg_engine`), meliputi direktori data tempatan `data_dir`, titik akhir rakan ke rakan berbilang nod `peer_endpoint_li`, awalan ruang kunci `keyspace`, perancangan teras `worker_core_cnt` / `pin_cpu_li`, memori pengendali `work_mem` dan tetingkap paginasi `paging_min` / `paging_max`, templat tamat masa lalai `default_org_timeout`, cache AutoID `autoid`, `on_conflict_defer_autoid`, polisi pendengaran TLS (`tls_mode` / `tls_cert` / `tls_key` / `plain_listen` / `tls_listen`), serta parameter penulisan semula penggunaan `usage_flush_interval_ms` / `usage_hourly_retention_day`.

Semua paparan ruang kunci dan bacaan/tulisan transaksi diakses secara statik dan generik melalui `anydb_spi_kv::KvStore`:

- Dalam proses daemon pengeluaran, `anydb_srv` melaksanakan penyesuaian `KvStore` melalui pajakan serpihan dan pautan storan objek (`ShardMgr` + `KvRpcClient` + `ObjStore`);
- Dalam ujian dan pengesahan terbenam, instans storan yang melaksanakan `KvStore` (seperti `anydb_mock_kv::spi::ScopedMemKvStore`) boleh disuntik secara terus, dan digabungkan dengan `EngineCtx::from_backend`, `SessionHandle` atau `AnyDbBuilder` untuk membina topologi teras tunggal atau berbilang teras.

Kekangan konfigurasi utama:

- `default_org_timeout` hanya berfungsi sebagai templat lalai semasa mencipta tenant dengan `CREATE ORG`; nilai lalai `0` bermakna tiada had; tamat masa sah sesi mengambil nilai terkecil antara konfigurasi bukan sifar pada empat peringkat: tenant, pangkalan data, peranan dan sesi.
- `tls_mode` secara lalai ialah `TlsMode::Disabled`; hanya mengkonfigurasi pasangan sijil melalui `tls_cert` / `tls_key` tidak akan mengaktifkan TLS secara automatik, manakala `TlsMode::Require` memerlukan sijil dan kunci peribadi serentak.
- `worker_core_cnt` mestilah lebih besar daripada atau sama dengan `1`, dan `paging_min` tidak boleh melebihi `paging_max`.
