# anydb

Is é `anydb` an pacáiste chun inneall leabaithe AnyDB a chomhlánú agus mar isteach prótacail: os cionn `anydb_runtime`, `anydb_pg_engine` agus `anydb_pg_server`, soláthraíonn sé cláráil modúil `PgModule` agus comhladh seirbhísí prótacail `PgProtocolServer` tríd an díghrádú statach glán, le húsáid chomhroinnte ag an nglacthaí `anydb_srv` agus ag na haigairtí in-inneall.

Glacann `anydb_runtime` (`CoreClusterRuntime`, `CoreKeyspaceSet`, `AnyDbConfig`) leis an nspás eochrach cúig-amhairc neamhspleách ar phrótacal, leis an gcatalóg an phlána rialaithe, le fógruithe neamhghníomhaíochta CDC, agus le comhordú cuntas agus pointí sábháilte GC; glacann `anydb_pg_engine` (`EngineCtx`, `SessionHandle`, `EmbedSqlSession`, `EmbedReplBackend`, `PgOrgAuth`, `KvOpener`, `AnyDbBuilder`, `AnyDbInstance`) le comhthéacs inneall PostgreSQL 19, le seisiúin SQL agus le cúilchúl cóipeála lóistigh, agus déantar rochtain stórála a chomhcheangal go haonfhoirmeach trí chomhéadan statach `anydb_spi_kv::KvStore`.

## Aontú modúl agus prótacal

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

## Easpóirt lárnacha

- `PgModule`: cur síos ar mhodúl prótacal PostgreSQL ó `anydb_pg_engine`; is é `5432` an port réamhshocraithe agus is é `"pg"` suaichead an spáis eochraigh.
- `EngineModuleDesc`: cuimsíonn sé `engine: EngineId`, `default_port: u16` agus `keyspace_suffix: &'static str`; taispeántar é trí `module_desc::<M>()` agus déantar na modúil atá cumasaithe sa chomhdhéanamh reatha a liostú in `module_li()`.
- `module_addr`: gineann sé seoladh éisteachta an mhodúil bunaithe ar IP seoladh éisteachta `base` arna thabhairt agus ar `EngineModuleDesc::default_port`.
- `PgProtocolServer<B, C = BackgroundCdcFeed>`: cineál seirbhíse prótacail ranníocaíochta stataigh bunaithe ar `PgHandler<EmbedSqlSession<B>, PgReplService<EmbedReplBackend<B, C>>, PgOrgAuth<B>, EmbedClusterHook<B, C>, KvOpener<B, C>>`; déanann sé `anydb_spi_net::ProtocolServerSpi` a chur chun feidhme.
- `open_protocol_server`: comhdaíonn sé `PgProtocolServer<B, C>` ó `Rc<EngineCtx<B>>`, ó ionadaí réamhshocraithe roghnach `default_org`, ó `ServerCfg` agus ó `NetCfg`.
- `server_module_set`: cruthaíonn sé `ServerModuleSet` statach ag am comhdhéantaimh ina bhfuil `PgModule` ann.

## Suisí gnéithe

Níl an pacáiste reatha ag nochtadh ach leathnúcháin ionsuithe PostgreSQL agus suisí ABI (tá `default = ["builtin_all", "pg_abi"]` cumasaithe go réamhshocraithe):

- `builtin_all`: cumasaíonn sé `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore` agus `pgext` go léir.
- `pg_abi`: cumasaíonn sé `anydb_pg_engine/pg_abi` go trédhearcach.

## Ailtireacht chumraíochta agus stórála

Sainmhíníonn `anydb_runtime` (agus ath-easpórthaíonn `anydb_pg_engine` é) an chumraíocht ionsuithe agus reatha `AnyDbConfig`, lena n-áirítear cartlann sonraí áitiúil `data_dir`, deiridhí idirpháirteacha il-nód `peer_endpoint_li`, roimhshuíomh an spáis eochraigh `keyspace`, pleanáil lárnach `worker_core_cnt` / `pin_cpu_li`, cuimhne oibreoirí `work_mem` agus fuinneog leathnaithe `paging_min` / `paging_max`, teimpléad tréimhse lofa réamhshocraithe `default_org_timeout`, taisc AutoID `autoid`, `on_conflict_defer_autoid`, straitéis éisteachta TLS (`tls_mode` / `tls_cert` / `tls_key` / `plain_listen` / `tls_listen`) agus paraiméadair scribeála tomhais `usage_flush_interval_ms` / `usage_hourly_retention_day`.

Déanann gach radharc spáis eochraigh agus gach léamh/scríobh trasdula rochtain ghinearálaithe statach trí `anydb_spi_kv::KvStore`:

- I bpróiseas cosantaíochta táirgthe, déanann `anydb_srv` oiriúnú `KvStore` a chur chun feidhme trí chonarthaí cíos roinne agus nasc stórála oibiachtaí (`ShardMgr` + `KvRpcClient` + `ObjStore`);
- I dtástálacha agus fíoruithe ionsuithe, is féidir sampla stórála a chur isteach go díreach a chuireann `KvStore` chun feidhme (mar shampla `anydb_mock_kv::spi::ScopedMemKvStore`), in éineacht le `EngineCtx::from_backend`, `SessionHandle` nó `AnyDbBuilder` chun topaileacht aon-chroí nó il-chroí a thógáil.

Srianta cumraíochta tábhachtacha:

- Níl `default_org_timeout` ach mar theimpléad réamhshocraithe ag cruthú ionadaithe le `CREATE ORG`; ciallaíonn `0` go réamhshocraithe nach bhfuil srian ann; roghnaítear an tréimhse lofa éifeachtach don seisiún mar an luach is lú idir na cumraíochtaí neamh-nialasacha sa cheithre leibhéal: ionadaí, bunachar sonraí, ról agus seisiún.
- Is é `TlsMode::Disabled` an réamhshocrú do `tls_mode`; ní chuirfidh cumraíocht péire teastaigh `tls_cert` / `tls_key` amháin TLS i gcumas go huathoibríoch; caithfidh `TlsMode::Require` teastach agus eochair phríobháideach a sholáthar araon.
- Caithfidh `worker_core_cnt` a bheith níos mó ná nó cothrom le `1`; ní féidir le `paging_min` a bheith níos mó ná `paging_max`.
