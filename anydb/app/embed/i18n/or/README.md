# anydb

`anydb` ହେଉଛି AnyDB ଏମ୍ବେଡେଡ୍ ଇଞ୍ଜିନ୍ ସଂଯୋଜନ ଓ ପ୍ରୋଟୋକଲ୍ ପ୍ରବେଶ ପ୍ୟାକେଜ୍: ଏହା `anydb_runtime`, `anydb_pg_engine` ଏବଂ `anydb_pg_server` ଉପରେ ଶୁଦ୍ଧ ଷ୍ଟାଟିକ୍ ବଣ୍ଟନ ଆଧାରିତ `PgModule` ମଡ୍ୟୁଲ୍ ପଞ୍ଜୀକରଣ ଓ `PgProtocolServer` ପ୍ରୋଟୋକଲ୍ ସେବା ସଂଯୋଜନ ପ୍ରଦାନ କରେ, ଯାହାକୁ ଡାଏମନ୍ ପ୍ରୋସେସ୍ `anydb_srv` ଏବଂ ପ୍ରୋସେସ୍-ଅଭ୍ୟନ୍ତରୀଣ କଲର୍‌ମାନେ ଉଭୟ ବ୍ୟବହାର କରିପାରନ୍ତି।

ପ୍ରୋଟୋକଲ୍-ନିରପେକ୍ଷ ପଞ୍ଚ-ଦୃଶ୍ୟ କୀସ୍ପେସ୍, କଣ୍ଟ୍ରୋଲ୍-ପ୍ଲେନ୍ ଡିରେକ୍ଟୋରି, CDC ଅଚଳ ସବ୍‌ସ୍କ୍ରିପ୍ସନ୍, ବିଲିଂ ଏବଂ GC ସେଫ୍‌ପଏଣ୍ଟ ସମନ୍ୱୟ `anydb_runtime`（`CoreClusterRuntime`, `CoreKeyspaceSet`, `AnyDbConfig`）ଦ୍ୱାରା ପରିଚାଳିତ ହୁଏ; PostgreSQL 19 ଇଞ୍ଜିନ୍ ପରିପ୍ରେକ୍ଷ୍ୟ, SQL ସେସନ୍ ଏବଂ ଲଜିକାଲ୍ ରେପ୍ଲିକେସନ୍ ବ୍ୟାକଏଣ୍ଡ `anydb_pg_engine`（`EngineCtx`, `SessionHandle`, `EmbedSqlSession`, `EmbedReplBackend`, `PgOrgAuth`, `KvOpener`, `AnyDbBuilder`, `AnyDbInstance`）ଦ୍ୱାରା ପରିଚାଳିତ ହୁଏ, ଏବଂ ଷ୍ଟୋରେଜ୍ ଆକ୍ସେସ୍ ସମସ୍ତେ `anydb_spi_kv::KvStore` ର ଷ୍ଟାଟିକ୍ ଇଣ୍ଟରଫେସ୍ ମାଧ୍ୟମରେ ଏକୀକୃତ ଭାବେ ସଂଯୋଗିତ ହୁଏ।

## ମଡ୍ୟୁଲ୍ ଓ ପ୍ରୋଟୋକଲ୍ ସଂଯୋଜନ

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

## ମୁଖ୍ୟ ଏକ୍ସପୋର୍ଟ୍‌ଗୁଡ଼ିକ

- `PgModule`: `anydb_pg_engine` ରୁ ଆସୁଥିବା PostgreSQL ପ୍ରୋଟୋକଲ୍ ମଡ୍ୟୁଲ୍ ବିବରଣୀ, ଡିଫଲ୍ଟ ପୋର୍ଟ `5432`, କୀସ୍ପେସ୍ ସଫିକ୍ସ `"pg"`।
- `EngineModuleDesc`: ଏଥିରେ `engine: EngineId`, `default_port: u16` ଏବଂ `keyspace_suffix: &'static str` ରହିଛି; ଏହାକୁ `module_desc::<M>()` ଦ୍ୱାରା ପ୍ରକ୍ଷେପଣ କରାଯାଏ ଏବଂ `module_li()` ରେ ବର୍ତ୍ତମାନ କମ୍ପାଇଲ୍ ସମୟରେ ସକ୍ରିୟ ମଡ୍ୟୁଲ୍‌ଗୁଡ଼ିକୁ ସୂଚୀବଦ୍ଧ କରାଯାଏ।
- `module_addr`: ଦିଆଯାଇଥିବା ଲିସେନ୍ ଠିକଣା `base` ର IP ଏବଂ `EngineModuleDesc::default_port` ଆଧାରରେ ମଡ୍ୟୁଲ୍ ଲିସେନ୍ ଠିକଣା ସୃଷ୍ଟି କରେ।
- `PgProtocolServer<B, C = BackgroundCdcFeed>`: `PgHandler<EmbedSqlSession<B>, PgReplService<EmbedReplBackend<B, C>>, PgOrgAuth<B>, EmbedClusterHook<B, C>, KvOpener<B, C>>` ଆଧାରିତ ଷ୍ଟାଟିକ୍ ବଣ୍ଟନ ପ୍ରୋଟୋକଲ୍ ସେବା ପ୍ରକାର, ଯାହା `anydb_spi_net::ProtocolServerSpi` କୁ କାର୍ଯ୍ୟାନ୍ୱୟନ କରେ।
- `open_protocol_server`: `Rc<EngineCtx<B>>`, ବୈକଳ୍ପିକ ଡିଫଲ୍ଟ ଟେନାଣ୍ଟ `default_org`, `ServerCfg` ଏବଂ `NetCfg` ଦ୍ୱାରା `PgProtocolServer<B, C>` କୁ ସଂଯୋଜନ କରେ।
- `server_module_set`: `PgModule` ଧାରଣ କରୁଥିବା କମ୍ପାଇଲ୍-ସମୟର ଷ୍ଟାଟିକ୍ `ServerModuleSet` ଗଠନ କରେ।

## ଫିଚର୍ ସ୍ୱିଚ୍‌ଗୁଡ଼ିକ

ବର୍ତ୍ତମାନର ପ୍ୟାକେଜ୍ କେବଳ PostgreSQL ଅନ୍ତର୍ନିହିତ ଏକ୍ସଟେନ୍ସନ୍ ଏବଂ ABI ସ୍ୱିଚ୍‌ଗୁଡ଼ିକ ଏକ୍ସପୋଜ୍ କରେ（ଡିଫଲ୍ଟରେ `default = ["builtin_all", "pg_abi"]` ସକ୍ରିୟ）:

- `builtin_all`: `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`, `pgext` ସମସ୍ତକୁ ଏକାସାଙ୍ଗେ ସକ୍ରିୟ କରେ।
- `pg_abi`: `anydb_pg_engine/pg_abi` କୁ ପାରଦର୍ଶୀ ଭାବେ ସକ୍ରିୟ କରେ।

## କନଫିଗରେସନ୍ ଓ ଷ୍ଟୋରେଜ୍ ସ୍ଥାପତ୍ୟ

ଏମ୍ବେଡେଡ୍ ଓ ରନ୍‌ଟାଇମ୍ କନଫିଗରେସନ୍ `AnyDbConfig` କୁ `anydb_runtime`（ଏବଂ `anydb_pg_engine` ରୁ ପୁନଃ-ଏକ୍ସପୋର୍ଟ୍ କରାଯାଇଛି）ଦ୍ୱାରା ପରିଭାଷିତ କରାଯାଏ, ଏହା ସ୍ଥାନୀୟ ଡାଟା ଡିରେକ୍ଟୋରି `data_dir`, ମଲ୍ଟି-ନୋଡ୍ ପିୟର୍ ଏଣ୍ଡପଏଣ୍ଟ୍ `peer_endpoint_li`, କୀସ୍ପେସ୍ ପ୍ରିଫିକ୍ସ `keyspace`, ମୁଖ୍ୟ ଯୋଜନା `worker_core_cnt` / `pin_cpu_li`, ଅପରେଟର୍ ମେମୋରି `work_mem` ଏବଂ ପେଜିଂ ୱିଣ୍ଡୋ `paging_min` / `paging_max`, ଡିଫଲ୍ଟ ଟାଇମ୍‌ଆଉଟ୍ ଟେମ୍ପ୍ଲେଟ୍ `default_org_timeout`, AutoID କ୍ୟାଶ୍ `autoid`, `on_conflict_defer_autoid`, TLS ଲିସେନ୍ ନୀତି（`tls_mode` / `tls_cert` / `tls_key` / `plain_listen` / `tls_listen`）ଏବଂ ମେଟ୍ରିକ୍ସ ଫ୍ଲଶ୍ ପାରାମିଟର୍ `usage_flush_interval_ms` / `usage_hourly_retention_day` କୁ ଆବରଣ କରେ।

ସମସ୍ତ କୀସ୍ପେସ୍ ଦୃଶ୍ୟ ଏବଂ ଟ୍ରାନ୍ଜାକ୍ସନ୍ ପଢ଼ା-ଲେଖା `anydb_spi_kv::KvStore` ର ଷ୍ଟାଟିକ୍ ଜେନେରିକ୍ ଆକ୍ସେସ୍ ମାଧ୍ୟମରେ ସଂଯୋଗିତ ହୁଏ:

- ଉତ୍ପାଦନ ଡାଏମନ୍ ପ୍ରୋସେସ୍‌ରେ `anydb_srv` ଶାର୍ଡ ଲିଜ୍ ଏବଂ ଅବଜେକ୍ଟ ଷ୍ଟୋରେଜ୍ ଲିଙ୍କ୍（`ShardMgr` + `KvRpcClient` + `ObjStore`）ଦ୍ୱାରା `KvStore` ଅନୁକୂଳନ କାର୍ଯ୍ୟାନ୍ୱୟନ କରେ;
- ଟେଷ୍ଟିଂ ଓ ଏମ୍ବେଡେଡ୍ ସତ୍ୟାପନରେ `KvStore` କୁ କାର୍ଯ୍ୟାନ୍ୱୟନ କରୁଥିବା ଷ୍ଟୋରେଜ୍ ଇନ୍‌ଷ୍ଟାନ୍ସ（ଯେପରିକି `anydb_mock_kv::spi::ScopedMemKvStore`）ସିଧାସଳଖ ପାସ୍ କରାଯାଇପାରେ ଏବଂ `EngineCtx::from_backend`, `SessionHandle` କିମ୍ବା `AnyDbBuilder` ସହିତ ସିଙ୍ଗଲ୍-କୋର୍ କିମ୍ବା ମଲ୍ଟି-କୋର୍ ଟୋପୋଲୋଜି ଗଠନ କରାଯାଇପାରେ।

ମୁଖ୍ୟ କନଫିଗରେସନ୍ ସୀମାବଦ୍ଧତା:

- `default_org_timeout` କେବଳ `CREATE ORG` ଦ୍ୱାରା ଟେନାଣ୍ଟ ସୃଷ୍ଟି ସମୟରେ ଡିଫଲ୍ଟ ଟେମ୍ପ୍ଲେଟ୍ ଭାବେ କାର୍ଯ୍ୟ କରେ; ଡିଫଲ୍ଟ `0` ର ଅର୍ଥ କୌଣସି ସୀମା ନାହିଁ। ସେସନ୍‌ର ପ୍ରଭାବୀ ଟାଇମ୍‌ଆଉଟ୍ ଟେନାଣ୍ଟ, ଡାଟାବେସ୍, ରୋଲ୍ ଏବଂ ସେସନ୍—ଏହି ଚାରି ସ୍ତରର ଅଶୂନ୍ୟ କନଫିଗରେସନ୍‌ମାନଙ୍କ ମଧ୍ୟରୁ ସର୍ବନିମ୍ନ ମୂଲ୍ୟ ନିଆଯାଏ।
- `tls_mode` ର ଡିଫଲ୍ଟ ମୂଲ୍ୟ `TlsMode::Disabled`। କେବଳ ସର୍ଟିଫିକେଟ୍ ପାଇଁ `tls_cert` / `tls_key` କନଫିଗର୍ କଲେ TLS ସ୍ୱୟଂଚାଳିତ ଭାବେ ସକ୍ରିୟ ହୁଏ ନାହିଁ; `TlsMode::Require` ପାଇଁ ସର୍ଟିଫିକେଟ୍ ଏବଂ ପ୍ରାଇଭେଟ୍ କୀ ଉଭୟ ଦେବାକୁ ପଡ଼ିବ।
- `worker_core_cnt` ଅତିକମ୍‌ରେ `1` ହେବାକୁ ପଡ଼ିବ, ଏବଂ `paging_min` `paging_max` ଠାରୁ ଅଧିକ ହେବାକୁ ପଡ଼ିବ ନାହିଁ।
