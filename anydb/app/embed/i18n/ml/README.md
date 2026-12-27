# anydb

`anydb` എന്നത് AnyDB എംബെഡഡ് എഞ്ചിൻ അസംബ്ലിയും പ്രോട്ടോക്കോൾ എൻട്രി പോയിന്റും നൽകുന്ന പാക്കേജാണ്: `anydb_runtime`, `anydb_pg_engine`, `anydb_pg_server` എന്നിവയുടെ അടിസ്ഥാനത്തിൽ, `anydb_srv` ഡീമൺ പ്രോസസ്സും പ്രോസസ്സിനുള്ളിലെ കോൾ ചെയ്യുന്നവരും പങ്കിടുന്നതിനായി ശുദ്ധമായ സ്റ്റാറ്റിക് ഡിസ്പാച്ച് ഉപയോഗിച്ചുള്ള `PgModule` മോഡ്യൂൾ രജിസ്ട്രേഷനും `PgProtocolServer` പ്രോട്ടോക്കോൾ സേവന അസംബ്ലിയും ഇത് നൽകുന്നു.

പ്രോട്ടോക്കോൾ-സ്വതന്ത്രമായ അഞ്ച്-വ്യൂ കീസ്പേസ്, കൺട്രോൾ-പ്ലെയിൻ ഡയറക്ടറി, CDC അസാധുവായ സബ്സ്ക്രിപ്ഷനുകൾ, ബില്ലിങ്, GC സേഫ്റ്റി പോയിന്റ് കോർഡിനേഷൻ എന്നിവ `anydb_runtime`（`CoreClusterRuntime`, `CoreKeyspaceSet`, `AnyDbConfig`） ഏറ്റെടുക്കുന്നു; PostgreSQL 19 എഞ്ചിൻ കോൺടെക്സ്റ്റ്, SQL സെഷനുകൾ, ലോജിക്കൽ റെപ്ലിക്കേഷൻ ബാക്കൻഡ് എന്നിവ `anydb_pg_engine`（`EngineCtx`, `SessionHandle`, `EmbedSqlSession`, `EmbedReplBackend`, `PgOrgAuth`, `KvOpener`, `AnyDbBuilder`, `AnyDbInstance`） ഏറ്റെടുക്കുന്നു; സ്റ്റോറേജ് ആക്സസ് എല്ലാം ഏകീകൃതമായി `anydb_spi_kv::KvStore` സ്റ്റാറ്റിക് ഇന്റർഫേസിലൂടെ കണക്റ്റ് ചെയ്യുന്നു.

## മോഡ്യൂളുകളുടെയും പ്രോട്ടോക്കോളുകളുടെയും അസംബ്ലി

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

## കോർ എക്സ്പോർട്ടുകൾ

- `PgModule`: `anydb_pg_engine`-ൽ നിന്നുള്ള PostgreSQL പ്രോട്ടോക്കോൾ മോഡ്യൂൾ വിവരണം; ഡിഫോൾട്ട് പോർട്ട് `5432` ആണ്, കീസ്പേസ് സഫിക്സ് `"pg"` ആണ്.
- `EngineModuleDesc`: `engine: EngineId`, `default_port: u16`, `keyspace_suffix: &'static str` എന്നിവ ഉൾക്കൊള്ളുന്നത്; `module_desc::<M>()` ഉപയോഗിച്ച് പ്രൊജക്റ്റ് ചെയ്ത് `module_li()`-യിൽ നിലവിൽ കമ്പൈൽ ചെയ്ത് സജീവമായ മോഡ്യൂളുകൾ എന്യുമറേറ്റ് ചെയ്യുന്നു.
- `module_addr`: നൽകിയിരിക്കുന്ന ലിസൺ അഡ്രസ് `base`-ന്റെ അടിസ്ഥാനത്തിൽ IP-യും `EngineModuleDesc::default_port` ഉപയോഗിച്ചും മോഡ്യൂൾ ലിസൺ അഡ്രസ് സൃഷ്ടിക്കുന്നു.
- `PgProtocolServer<B, C = BackgroundCdcFeed>`: `PgHandler<EmbedSqlSession<B>, PgReplService<EmbedReplBackend<B, C>>, PgOrgAuth<B>, EmbedClusterHook<B, C>, KvOpener<B, C>>`-നെ അടിസ്ഥാനമാക്കിയുള്ള സ്റ്റാറ്റിക് ഡിസ്പാച്ച് പ്രോട്ടോക്കോൾ സേവന ടൈപ്പ്; `anydb_spi_net::ProtocolServerSpi` നടപ്പിലാക്കുന്നു.
- `open_protocol_server`: `Rc<EngineCtx<B>>`, ഐച്ഛിക ഡിഫോൾട്ട് ടെനന്റ് `default_org`, `ServerCfg`, `NetCfg` എന്നിവ ഉപയോഗിച്ച് `PgProtocolServer<B, C>` അസംബ്ലി ചെയ്യുന്നു.
- `server_module_set`: `PgModule` ഉൾക്കൊള്ളുന്ന കമ്പൈൽ-ടൈം സ്റ്റാറ്റിക് `ServerModuleSet` നിർമ്മിക്കുന്നു.

## ഫീച്ചർ സ്വിച്ചുകൾ

നിലവിലെ പാക്കേജ് PostgreSQL ഇൻബിൽട്ട് എക്സ്റ്റൻഷനുകളുടെയും ABI സ്വിച്ചുകളുടെയും ഫീച്ചറുകൾ മാത്രമാണ് എക്സ്പോർട്ട് ചെയ്യുന്നത്（ഡിഫോൾട്ടായി `default = ["builtin_all", "pg_abi"]` സജീവമാണ്）:

- `builtin_all`: `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`, `pgext` എന്നിവ ഒരുമിച്ച് സജീവമാക്കുന്നു.
- `pg_abi`: `anydb_pg_engine/pg_abi` പാസ്-ത്രൂ ആയി സജീവമാക്കുന്നു.

## കോൺഫിഗറേഷനും സ്റ്റോറേജ് ആർക്കിടെക്ചറും

എംബെഡഡ്- റൺടൈം കോൺഫിഗറേഷനായ `AnyDbConfig` `anydb_runtime`（അതുപോലെ `anydb_pg_engine`-ൽ നിന്ന് റീഎക്സ്പോർട്ട് ചെയ്യുന്നു） നിർവചിക്കുന്നു; ഇത് ലോക്കൽ ഡാറ്റാ ഡയറക്ടറി `data_dir`, മൾട്ടി-നോഡ് പിയർ എൻഡ്പോയിന്റുകൾ `peer_endpoint_li`, കീസ്പേസ് പ്രീഫിക്സ് `keyspace`, കോർ പ്ലാനിങ് `worker_core_cnt` / `pin_cpu_li`, ഓപ്പറേറ്റർ മെമ്മറി `work_mem`, പേജിങ് വിൻഡോകൾ `paging_min` / `paging_max`, ഡിഫോൾട്ട് ടൈംഔട്ട് ടെംപ്ലേറ്റ് `default_org_timeout`, AutoID കാഷ് `autoid`, `on_conflict_defer_autoid`, TLS ലിസൺ പോളിസികൾ（`tls_mode` / `tls_cert` / `tls_key` / `plain_listen` / `tls_listen`）, കൂടാതെ ഉപയോഗം ഫ്ലഷ് ചെയ്യുന്നതിനുള്ള പാരാമീറ്ററുകളായ `usage_flush_interval_ms` / `usage_hourly_retention_day` എന്നിവ ഉൾപ്പെടുന്നു.

എല്ലാ കീസ്പേസ് വ്യൂകളും ട്രാൻസാക്ഷൻ റീഡ്/റൈറ്റുകളും `anydb_spi_kv::KvStore` സ്റ്റാറ്റിക് ജനറിക് ഇന്റർഫേസിലൂടെ ആക്സസ് ചെയ്യുന്നു:

- പ്രൊഡക്ഷൻ ഡീമൺ പ്രോസസ്സിൽ `anydb_srv` ഷാർഡ് ലീസുകളും ഓബ്ജക്റ്റ് സ്റ്റോറേജ് ലിങ്കുകളും（`ShardMgr` + `KvRpcClient` + `ObjStore`） ഉപയോഗിച്ച് `KvStore` അഡാപ്റ്റേഷൻ നടപ്പിലാക്കുന്നു;
- ടെസ്റ്റിങ്ങിലും എംബെഡഡ് വെരിഫിക്കേഷനിലും `KvStore` നടപ്പിലാക്കുന്ന സ്റ്റോറേജ് ഇൻസ്റ്റൻസുകളെ（ഉദാഹരണത്തിന് `anydb_mock_kv::spi::ScopedMemKvStore`） നേരിട്ട് നൽകാം; `EngineCtx::from_backend`, `SessionHandle`, അല്ലെങ്കിൽ `AnyDbBuilder` എന്നിവയോടൊപ്പം സിംഗിൾ-കോർ അല്ലെങ്കിൽ മൾട്ടി-കോർ ടോപ്പോളജികൾ നിർമ്മിക്കാം.

പ്രധാന കോൺഫിഗറേഷൻ നിയന്ത്രണങ്ങൾ:

- `default_org_timeout` `CREATE ORG` ഉപയോഗിച്ച് ടെനന്റ് സൃഷ്ടിക്കുമ്പോഴുള്ള ഡിഫോൾട്ട് ടെംപ്ലേറ്റായി മാത്രമാണ് പ്രവർത്തിക്കുന്നത്; ഡിഫോൾട്ട് മൂല്യം `0` ആണെങ്കിൽ പരിധിയില്ലെന്നാണ് അർഥം. സെഷന്റെ സജീവ ടൈംഔട്ട് ടെനന്റ്, ഡാറ്റാബേസ്, റോൾ, സെഷൻ എന്നീ നാല് നിലകളിലെ ശൂന്യമല്ലാത്ത കോൺഫിഗറേഷനുകളിൽ ഏറ്റവും കുറഞ്ഞതാണ്.
- `tls_mode`-ന്റെ ഡിഫോൾട്ട് മൂല്യം `TlsMode::Disabled` ആണ്; `tls_cert` / `tls_key` എന്നിവ മാത്രം കോൺഫിഗർ ചെയ്താൽ TLS സ്വയം സജീവമാകില്ല; `TlsMode::Require` ഉപയോഗിക്കാൻ സർട്ടിഫിക്കറ്റും പ്രൈവറ്റ് കീയും ഒരുമിച്ച് നൽകണം.
- `worker_core_cnt` `1`-ൽ കുറയാത്തതായിരിക്കണം; `paging_min`, `paging_max`-നെക്കാൾ കൂടാൻ പാടില്ല.
