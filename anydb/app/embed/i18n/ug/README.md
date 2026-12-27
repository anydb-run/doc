# anydb

`anydb` بولسا AnyDB قىستۇرۇلما ماتورىنى قۇراشتۇرۇش ۋە پروتوكول كىرىش نۇقتىسى باكىتى: `anydb_runtime`، `anydb_pg_engine` ۋە `anydb_pg_server` نىڭ ئاساسىدا پۈتۈنلەي سىتاتىك تەقسىملەنگەن `PgModule` مودۇلىنى تىزىمغا ئالدۇرۇش ۋە `PgProtocolServer` پروتوكول مۇلازىمىتىنى قۇراشتۇرۇش مۇلازىمىتى بىلەن تەمىنلەيدۇ؛ بۇ مۇلازىمەت `anydb_srv` ساقلىغۇچ جەريانى ۋە جەريان ئىچىدىكى چاقىرغۇچىلار تەرىپىدىن ئورتاق ئىشلىتىلىدۇ.

پروتوكولدىن مۇستەقىل بەش كۆرۈنۈش ئاچقۇچ بوشلۇقى، كونترول يۈزى كاتالوگى، CDC نىڭ كۈچسىزلىنىش ئەگىشىشى، ھەق ئېلىش ۋە GC بىخەتەرلىك نۇقتىلىرىنىڭ ماسلاشتۇرۇلۇشىنى `anydb_runtime`（`CoreClusterRuntime`، `CoreKeyspaceSet`، `AnyDbConfig`） ئۈستىگە ئالىدۇ؛ PostgreSQL 19 ماتور مەزمۇنى، SQL سۇھبىتى ۋە لوگىكىلىق كۆپەيتىش ئارقا ئۇلىنىشىنى `anydb_pg_engine`（`EngineCtx`، `SessionHandle`، `EmbedSqlSession`، `EmbedReplBackend`، `PgOrgAuth`، `KvOpener`، `AnyDbBuilder`، `AnyDbInstance`） ئۈستىگە ئالىدۇ؛ ساقلاشقا كىرىش بولسا بىرلىكتە `anydb_spi_kv::KvStore` نىڭ سىتاتىك ئارايۈزى ئارقىلىق ئۇلىنىدۇ.

## مودۇل ۋە پروتوكول قۇراشتۇرۇش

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

## ئاساسلىق ئېكسپورتلار

- `PgModule`: `anydb_pg_engine` دىن كەلگەن PostgreSQL پروتوكول مودۇلى تەسۋىرى؛ كۆڭۈلدىكى پورت `5432`، ئاچقۇچ بوشلۇقى سۇفيكسى `"pg"`.
- `EngineModuleDesc`: `engine: EngineId`، `default_port: u16` ۋە `keyspace_suffix: &'static str` نى ئۆز ئىچىگە ئالىدۇ؛ `module_desc::<M>()` ئارقىلىق پرويېكسىيە قىلىنىپ، `module_li()` دا ھازىر كومپىلياتسىيە قىلىنغان ۋە قوزغىتىلغان مودۇللار تىزىملىنىدۇ.
- `module_addr`: بەلگىلەنگەن ئاڭلاش ئادرېسى `base` نىڭ IP سى ۋە `EngineModuleDesc::default_port` ئاساسىدا مودۇلنىڭ ئاڭلاش ئادرېسىنى ھاسىل قىلىدۇ.
- `PgProtocolServer<B, C = BackgroundCdcFeed>`: `PgHandler<EmbedSqlSession<B>, PgReplService<EmbedReplBackend<B, C>>, PgOrgAuth<B>, EmbedClusterHook<B, C>, KvOpener<B, C>>` غا ئاساسلانغان سىتاتىك تەقسىملەنگەن پروتوكول مۇلازىمىتى تىپى بولۇپ، `anydb_spi_net::ProtocolServerSpi` نى ئەمەلگە ئاشۇرىدۇ.
- `open_protocol_server`: `Rc<EngineCtx<B>>`، تاللاشلىق كۆڭۈلدىكى ئىجارەدار `default_org`، `ServerCfg` ۋە `NetCfg` ئارقىلىق `PgProtocolServer<B, C>` نى قۇراشتۇرىدۇ.
- `server_module_set`: `PgModule` نى ئۆز ئىچىگە ئالغان كومپىلياتسىيە ۋاقتىدىكى سىتاتىك `ServerModuleSet` نى قۇرىدۇ.

## ئالاھىدىلىك قوشۇقلىرى

ھازىرقى باك پەقەت PostgreSQL نىڭ ئىچكى كېڭەيتىلمىلىرى ۋە ABI قوشۇقلىرىنىلا ئوتتۇرىغا قويىدۇ（كۆڭۈلدىكى قوزغىتىلغانلار `default = ["builtin_all", "pg_abi"]`）:

- `builtin_all`: `pg_trgm`، `pgcrypto`، `uuid_ossp`، `citext`، `unaccent`، `fuzzystrmatch`، `pgvector`، `hstore` ۋە `pgext` نى بىرلا ۋاقىتتا قوزغىتىدۇ.
- `pg_abi`: `anydb_pg_engine/pg_abi` نى بىۋاسىتە قوزغىتىدۇ.

## تەڭشەك ۋە ساقلاش قۇرۇلمىسى

قىستۇرۇلما ۋە يۈرۈش ۋاقتى تەڭشەكلىرىدىكى `AnyDbConfig` نى `anydb_runtime`（شۇنداقلا `anydb_pg_engine` ئارقىلىق قايتا ئېكسپورت قىلىنىدۇ） بەلگىلەيدۇ؛ بۇ يەرلىك سانلىق مەلۇمات قىسقۇچى `data_dir`، كۆپ تۈگۈنلۈك تەڭداش ئۇلىنىش نۇقتىلىرى `peer_endpoint_li`، ئاچقۇچ بوشلۇقى ئالدىقى `keyspace`، ئاساسىي پىلانلاش `worker_core_cnt` / `pin_cpu_li`، ئوپېراتور ئىچكى سىغىمى `work_mem` ۋە بەت بۆلۈش دېرىزىسى `paging_min` / `paging_max`، كۆڭۈلدىكى ۋاقىت توشۇش قېلىپى `default_org_timeout`، AutoID كېشىسى `autoid`، `on_conflict_defer_autoid`، TLS ئاڭلاش سىياسىتى（`tls_mode` / `tls_cert` / `tls_key` / `plain_listen` / `tls_listen`） ۋە مىقدار ھېسابلاشنى يېڭىلاش پارامېتىرلىرى `usage_flush_interval_ms` / `usage_hourly_retention_day` نى قاپلايدۇ.

بارلىق ئاچقۇچ بوشلۇقى كۆرۈنۈشلىرى ۋە مەمۇراتىۋ ئوقۇش-يېزىش ھەرىكەتلىرى `anydb_spi_kv::KvStore` نىڭ سىتاتىك گېنېرىك ئۇلىنىشى ئارقىلىق ئېلىنىدۇ:

- ئىشلەپچىقىرىش ساقلىغۇچ جەريانىدا `anydb_srv` پارچە ئىجارە مۇساپىسى ۋە ئوبيېكت ساقلاش زەنجىرى（`ShardMgr` + `KvRpcClient` + `ObjStore`） ئارقىلىق `KvStore` نى ماسلاشتۇرىدۇ؛
- سىناق ۋە قىستۇرۇلما دەلىللەش جەريانىدا `KvStore` نى ئەمەلگە ئاشۇرىدىغان ساقلاش ئەندىزىسىنى（مەسىلەن `anydb_mock_kv::spi::ScopedMemKvStore`） بىۋاسىتە كىرگۈزۈپ، `EngineCtx::from_backend`، `SessionHandle` ياكى `AnyDbBuilder` بىلەن بىر يادرو ياكى كۆپ يادرو توپولوگىيەسى قۇرغىلى بولىدۇ.

مۇھىم تەڭشەك چەكلىمىلىرى:

- `default_org_timeout` پەقەت `CREATE ORG` ئارقىلىق ئىجارەدار قۇرغاندا كۆڭۈلدىكى قېلىپ بولۇپ ھېسابلىنىدۇ؛ كۆڭۈلدىكى `0` چەكلىمە يوقلۇقىنى بىلدۈرىدۇ. سۇھبەتنىڭ ئەمەلىي ۋاقىت توشۇشى ئىجارەدار، ئۇچۇر ئامبىرى، رول ۋە سۇھبەت قاتلىمىدىكى نۆل بولمىغان تەڭشەكلەرنىڭ ئەڭ كىچىكىدىن ئېلىنىدۇ.
- `tls_mode` نىڭ كۆڭۈلدىكى قىممىتى `TlsMode::Disabled`؛ پەقەت گۇۋاھنامە جۈپى `tls_cert` / `tls_key` نى تەڭشەش TLS نى ئاپتوماتىك قوزغىتمىدى، `TlsMode::Require` بولسا گۇۋاھنامە ۋە شەخسىي ئاچقۇچنىڭ ھەر ئىككىسىنى تەمىنلەشنى تەلەپ قىلىدۇ.
- `worker_core_cnt` چوقۇم `1` دىن كەم بولماسلىقى، `paging_min` بولسا `paging_max` دىن ئېشىپ كەتمەسلىكى كېرەك.
