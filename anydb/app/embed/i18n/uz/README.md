# anydb

`anydb` — AnyDB joylashtirilgan dvigatelini yig‘ish va protokollar kirish nuqtasi paketi: u `anydb_runtime`, `anydb_pg_engine` va `anydb_pg_server` ustida sof statik taqsimlangan `PgModule` modullarini ro‘yxatga olish hamda `PgProtocolServer` protokoli xizmatlarini yig‘ishni taqdim etadi; undan `anydb_srv` demoni va jarayon ichidagi chaqiruvchilar birgalikda foydalanadi.

Protokoldan mustaqil besh ko‘rinishli kalitlar makoni, boshqaruv sirtkatalogi, CDC bekor qilingan obunalari, hisob-kitob va GC xavfsizlik nuqtalarini muvofiqlashtirish `anydb_runtime` (`CoreClusterRuntime`, `CoreKeyspaceSet`, `AnyDbConfig`) tomonidan ta’minlanadi; PostgreSQL 19 dvigatel konteksti, SQL sessiyalari va mantiqiy replikatsiya backendlari `anydb_pg_engine` (`EngineCtx`, `SessionHandle`, `EmbedSqlSession`, `EmbedReplBackend`, `PgOrgAuth`, `KvOpener`, `AnyDbBuilder`, `AnyDbInstance`) tomonidan ta’minlanadi, saqlashga kirish esa yagona tarzda `anydb_spi_kv::KvStore` statik interfeysi orqali ulanadi.

## Modullar va protokollarni yig‘ish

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

## Asosiy eksportlar

- `PgModule`: `anydb_pg_engine` dan olingan PostgreSQL protokoli moduli tavsifi; standart port — `5432`, kalitlar makoni suffiksi — `"pg"`.
- `EngineModuleDesc`: `engine: EngineId`, `default_port: u16` va `keyspace_suffix: &'static str` ni o‘z ichiga oladi; u `module_desc::<M>()` orqali proyeksiyalanadi va `module_li()` da joriy kompilyatsiyada yoqilgan modullar ro‘yxatga olinadi.
- `module_addr`: berilgan tinglov manzili `base` ning IP manzili va `EngineModuleDesc::default_port` asosida modulning tinglov manzilini hosil qiladi.
- `PgProtocolServer<B, C = BackgroundCdcFeed>`: `PgHandler<EmbedSqlSession<B>, PgReplService<EmbedReplBackend<B, C>>, PgOrgAuth<B>, EmbedClusterHook<B, C>, KvOpener<B, C>>` ga asoslangan statik taqsimlangan protokol xizmati turi bo‘lib, `anydb_spi_net::ProtocolServerSpi` ni amalga oshiradi.
- `open_protocol_server`: `Rc<EngineCtx<B>>`, ixtiyoriy standart tenant `default_org`, `ServerCfg` va `NetCfg` yordamida `PgProtocolServer<B, C>` ni yig‘adi.
- `server_module_set`: `PgModule` ni o‘z ichiga olgan kompilyatsiya paytidagi statik `ServerModuleSet` ni tuzadi.

## Xususiyatlar kalitlari

Joriy paket faqat PostgreSQL ichki kengaytmalari va ABI kalitlarini taqdim etadi (standart ravishda `default = ["builtin_all", "pg_abi"]` yoqilgan):

- `builtin_all`: `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`, `pgext` kengaytmalarini birgalikda yoqadi.
- `pg_abi`: `anydb_pg_engine/pg_abi` ni o‘tkazib yoqadi.

## Konfiguratsiya va saqlash arxitekturasi

Joylashtirilgan va ish vaqti konfiguratsiyasi `AnyDbConfig` `anydb_runtime` (shuningdek, `anydb_pg_engine` tomonidan qayta eksport qilinadi) tomonidan aniqlanadi; u mahalliy ma’lumotlar katalogi `data_dir`, ko‘p tugunli tengdoshlar uchun endpointlar `peer_endpoint_li`, kalitlar makoni prefiksi `keyspace`, asosiy rejalashtirish `worker_core_cnt` / `pin_cpu_li`, operator xotirasi `work_mem` va sahifalash oynalari `paging_min` / `paging_max`, standart kechikish shabloni `default_org_timeout`, AutoID keshi `autoid`, `on_conflict_defer_autoid`, TLS tinglov strategiyasi (`tls_mode` / `tls_cert` / `tls_key` / `plain_listen` / `tls_listen`), shuningdek, hisob-kitob ma’lumotlarini yozish parametrlari `usage_flush_interval_ms` / `usage_hourly_retention_day` ni qamrab oladi.

Barcha kalitlar makoni ko‘rinishlari va tranzaksiyali o‘qish-yozish operatsiyalari `anydb_spi_kv::KvStore` statik umumlashtirish orqali ulanadi:

- Ishlab chiqarish demonida `anydb_srv` fragmentlar ijarasi va obyekt saqlash tarmog‘i (`ShardMgr` + `KvRpcClient` + `ObjStore`) orqali `KvStore` moslashtiruvchini amalga oshiradi;
- Sinov va joylashtirilgan tekshiruvlarda `KvStore` ni amalga oshiruvchi saqlash instansini (masalan, `anydb_mock_kv::spi::ScopedMemKvStore`) bevosita uzatish mumkin; u `EngineCtx::from_backend`, `SessionHandle` yoki `AnyDbBuilder` bilan birga bir yadroli yoki ko‘p yadroli topologiya qurish uchun ishlatiladi.

Muhim konfiguratsiya cheklovlari:

- `default_org_timeout` faqat `CREATE ORG` orqali tenant yaratishda standart shablon sifatida ishlatiladi, standart qiymat `0` cheklov yo‘qligini bildiradi; sessiyaning amaldagi kechikish vaqti tenant, ma’lumotlar bazasi, rol va sessiya — to‘rt darajadagi nolga teng bo‘lmagan konfiguratsiyalarning eng kichik qiymatini oladi.
- `tls_mode` standart ravishda `TlsMode::Disabled` bo‘ladi; faqat `tls_cert` / `tls_key` sertifikat juftligini sozlash TLS ni avtomatik yoqmaydi, `TlsMode::Require` uchun sertifikat va shaxsiy kalit birgalikda taqdim etilishi shart.
- `worker_core_cnt` `1` dan katta yoki teng bo‘lishi, `paging_min` esa `paging_max` dan oshmasligi kerak.
