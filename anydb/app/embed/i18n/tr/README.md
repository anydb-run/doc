# anydb

`anydb`, AnyDB gömülü motoru montajı ve protokol giriş paketidir: `anydb_runtime`, `anydb_pg_engine` ve `anydb_pg_server` katmanları üzerinde yalnızca statik dağıtımlı `PgModule` modül kaydı ile `PgProtocolServer` protokol hizmeti montajı sağlar; bu hizmetler `anydb_srv` arka plan işlemi ve işlem içi çağırıcılar tarafından ortaklaşa kullanılır.

Protokolden bağımsız beş görünümlü anahtar uzayı, kontrol düzlemi dizini, CDC geçersiz abonelikleri, ücretlendirme ve GC güvenlik noktası koordinasyonu `anydb_runtime` (`CoreClusterRuntime`, `CoreKeyspaceSet`, `AnyDbConfig`) tarafından üstlenilir; PostgreSQL 19 motoru bağlamı, SQL oturumları ve mantıksal replikasyon arka uçları ise `anydb_pg_engine` (`EngineCtx`, `SessionHandle`, `EmbedSqlSession`, `EmbedReplBackend`, `PgOrgAuth`, `KvOpener`, `AnyDbBuilder`, `AnyDbInstance`) tarafından yönetilir; depolama erişimi ise tek tip olarak `anydb_spi_kv::KvStore` statik arayüzü üzerinden bağlanır.

## Modül ve protokol montajı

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

## Çekirdek dışa aktarımlar

- `PgModule`: `anydb_pg_engine` modülünden gelen PostgreSQL protokol modülü tanımıdır; varsayılan portu `5432`, anahtar uzayı soneki ise `"pg"` şeklindedir.
- `EngineModuleDesc`: `engine: EngineId`, `default_port: u16` ve `keyspace_suffix: &'static str` alanlarını içerir; `module_desc::<M>()` aracılığıyla yansıtılır ve `module_li()` içinde derleme sırasında etkinleştirilmiş modüller listelenir.
- `module_addr`: Verilen dinleme adresi `base` üzerindeki IP ve `EngineModuleDesc::default_port` değerine dayanarak modül dinleme adresini oluşturur.
- `PgProtocolServer<B, C = BackgroundCdcFeed>`: `PgHandler<EmbedSqlSession<B>, PgReplService<EmbedReplBackend<B, C>>, PgOrgAuth<B>, EmbedClusterHook<B, C>, KvOpener<B, C>>` temelinde statik dağıtımlı bir protokol hizmeti türüdür ve `anydb_spi_net::ProtocolServerSpi` arayüzünü uygular.
- `open_protocol_server`: `Rc<EngineCtx<B>>`, isteğe bağlı varsayılan kiracı `default_org`, `ServerCfg` ve `NetCfg` üzerinden `PgProtocolServer<B, C>` örneğini kurar.
- `server_module_set`: `PgModule` içeren, derleme zamanı statik bir `ServerModuleSet` oluşturur.

## Özellik anahtarları

Bu paket yalnızca PostgreSQL yerleşik uzantılarını ve ABI anahtarlarını sunar (varsayılan olarak `default = ["builtin_all", "pg_abi"]` etkinleştirilmiştir):

- `builtin_all`: `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`, `pgext` uzantılarının tümünü aynı anda etkinleştirir.
- `pg_abi`: `anydb_pg_engine/pg_abi` özelliğinin doğrudan etkinleştirilmesini sağlar.

## Yapılandırma ve depolama mimarisi

Gömülü ve çalışma zamanı yapılandırması olan `AnyDbConfig`, `anydb_runtime` (ve `anydb_pg_engine` tarafından yeniden dışa aktarılarak) tarafından tanımlanır; yerel veri dizini `data_dir`, çok düğümlü eş uç noktalar `peer_endpoint_li`, anahtar uzayı ön eki `keyspace`, çekirdek planlama `worker_core_cnt` / `pin_cpu_li`, operatör belleği `work_mem` ve sayfalama pencereleri `paging_min` / `paging_max`, varsayılan zaman aşımı şablonu `default_org_timeout`, AutoID önbelleği `autoid`, `on_conflict_defer_autoid`, TLS dinleme politikası (`tls_mode` / `tls_cert` / `tls_key` / `plain_listen` / `tls_listen`) ile kullanım ölçümü yazma parametreleri `usage_flush_interval_ms` / `usage_hourly_retention_day` alanlarını kapsar.

Tüm anahtar uzayı görünümleri ve işlem okuma/yazma işlemleri `anydb_spi_kv::KvStore` statik genelleştirmesi üzerinden bağlanır:

- Üretim arka plan işleminde `anydb_srv`, parçalama kiralama ve nesne depolama zinciri (`ShardMgr` + `KvRpcClient` + `ObjStore`) üzerinden `KvStore` uyarlamasını gerçekleştirir;
- Test ve gömülü doğrulamada `KvStore` arayüzünü uygulayan bir depolama örneği (örneğin `anydb_mock_kv::spi::ScopedMemKvStore`) doğrudan aktarılabilir; bu örnek `EngineCtx::from_backend`, `SessionHandle` veya `AnyDbBuilder` ile birlikte tek çekirdekli veya çok çekirdekli topolojiler oluşturmak için kullanılabilir.

Önemli yapılandırma kısıtlamaları:

- `default_org_timeout` yalnızca `CREATE ORG` ile kiracı oluşturulurken varsayılan şablon olarak kullanılır; varsayılan `0` sınırsız olduğunu belirtir; oturumun geçerli zaman aşımı süresi ise kiracı, veritabanı, rol ve oturum olmak üzere dört katmandaki sıfır olmayan yapılandırmaların en küçüğü olarak alınır.
- `tls_mode` varsayılan olarak `TlsMode::Disabled` değerindedir; yalnızca `tls_cert` / `tls_key` sertifika çiftinin yapılandırılması TLS'i otomatik olarak açmaz; `TlsMode::Require` için hem sertifika hem de özel anahtar birlikte sağlanmalıdır.
- `worker_core_cnt` değeri `1` veya daha büyük olmalıdır; `paging_min` değeri `paging_max` değerini aşamaz.
