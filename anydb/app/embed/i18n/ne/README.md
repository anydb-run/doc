# anydb

`anydb` AnyDB एम्बेडेड इन्जिन असेम्ब्ली र प्रोटोकल इनट्री प्याकेज हो: यसले `anydb_runtime`, `anydb_pg_engine` र `anydb_pg_server` माथि शुद्ध स्ट्याटिक डिस्प्याचमा आधारित `PgModule` मोड्युल रजिस्ट्रेसन र `PgProtocolServer` प्रोटोकल सेवा असेम्ब्ली प्रदान गर्छ, जुन डेमन प्रोसेस `anydb_srv` र इन-प्रोसेस कलर दुवैले साझा रूपमा प्रयोग गर्न सक्छन्।

प्रोटोकल-निरपेक्ष पाँच-दृश्य कुञ्जी-स्पेस, नियन्त्रण-तह क्याटालाग, CDC अमान्यता सदस्यता, मीटरिङ र GC सुरक्षित-बिन्दु समन्वय `anydb_runtime`（`CoreClusterRuntime`, `CoreKeyspaceSet`, `AnyDbConfig`）ले सम्हाल्छ; PostgreSQL 19 इन्जिन सन्दर्भ, SQL सत्र र लोजिकल रेप्लिकेसन ब्याकएन्ड `anydb_pg_engine`（`EngineCtx`, `SessionHandle`, `EmbedSqlSession`, `EmbedReplBackend`, `PgOrgAuth`, `KvOpener`, `AnyDbBuilder`, `AnyDbInstance`）ले सम्हाल्छ, र स्टोरेज पहुँच एकीकृत रूपमा `anydb_spi_kv::KvStore` को स्ट्याटिक इन्टरफेसमार्फत जोडिन्छ।

## मोड्युल र प्रोटोकल असेम्ब्ली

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

## मुख्य निर्यात

- `PgModule`: `anydb_pg_engine` बाट प्राप्त PostgreSQL प्रोटोकल मोड्युल विवरण, डिफल्ट पोर्ट `5432`, कुञ्जी-स्पेस प्रत्यय `"pg"`।
- `EngineModuleDesc`: यसमा `engine: EngineId`, `default_port: u16` र `keyspace_suffix: &'static str` समावेश छन्; `module_desc::<M>()` द्वारा प्रक्षेपण गरिन्छ र `module_li()` मा हाल कम्पाइल गरी सक्रिय मोड्युलहरू सूचीबद्ध गरिन्छ।
- `module_addr`: दिइएको लिस्निङ ठेगाना `base` को IP र `EngineModuleDesc::default_port` मा आधारित मोड्युल लिस्निङ ठेगाना उत्पन्न गर्छ।
- `PgProtocolServer<B, C = BackgroundCdcFeed>`: `PgHandler<EmbedSqlSession<B>, PgReplService<EmbedReplBackend<B, C>>, PgOrgAuth<B>, EmbedClusterHook<B, C>, KvOpener<B, C>>` मा आधारित स्ट्याटिक डिस्प्याच प्रोटोकल सेवा प्रकार, जुन `anydb_spi_net::ProtocolServerSpi` कार्यान्वयन गर्छ।
- `open_protocol_server`: `Rc<EngineCtx<B>>`, वैकल्पिक डिफल्ट टेनेन्ट `default_org`, `ServerCfg` र `NetCfg` बाट `PgProtocolServer<B, C>` असेम्ब्ली गर्छ।
- `server_module_set`: `PgModule` समावेश गर्ने कम्पाइल-टाइम स्ट्याटिक `ServerModuleSet` निर्माण गर्छ।

## फिचर स्विच

हालको प्याकेजले PostgreSQL इनबिल्ट एक्सटेन्सन र ABI स्विच मात्र सार्वजनिक गर्छ（डिफल्टमा `default = ["builtin_all", "pg_abi"]` सक्रिय हुन्छ）:

- `builtin_all`: `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`, `pgext` सबै एकैसाथ सक्रिय गर्छ।
- `pg_abi`: `anydb_pg_engine/pg_abi` लाई पारदर्शी रूपमा सक्रिय गर्छ।

## कन्फिगरेसन र स्टोरेज आर्किटेक्चर

एम्बेडेड र रनटाइम कन्फिगरेसन `AnyDbConfig` लाई `anydb_runtime`（तथा `anydb_pg_engine` बाट पुनःनिर्यात）ले परिभाषित गर्छ; यसले स्थानीय डेटा डाइरेक्टरी `data_dir`, मल्टिनोड पेयर इन्डपोइन्ट `peer_endpoint_li`, कुञ्जी-स्पेस प्रिफिक्स `keyspace`, कोर योजना `worker_core_cnt` / `pin_cpu_li`, अपरेटर मेमोरी `work_mem` र पेजिङ विन्डो `paging_min` / `paging_max`, डिफल्ट टाइमआउट टेम्प्लेट `default_org_timeout`, AutoID क्यास `autoid`, `on_conflict_defer_autoid`, TLS लिस्निङ नीति（`tls_mode` / `tls_cert` / `tls_key` / `plain_listen` / `tls_listen`）तथा मीटरिङ फ्लस प्यारामिटर `usage_flush_interval_ms` / `usage_hourly_retention_day` समेट्छ।

सबै कुञ्जी-स्पेस दृश्य र ट्रान्जेक्सनका रिड-राइट सञ्चालनहरू `anydb_spi_kv::KvStore` को स्ट्याटिक जेनेरिक इन्टरफेसमार्फत पहुँच गरिन्छ:

- प्रोडक्सन डेमन प्रोसेसमा `anydb_srv` ले शार्ड लिज र अब्जेक्ट स्टोरेज लिंक（`ShardMgr` + `KvRpcClient` + `ObjStore`）मार्फत `KvStore` एडाप्टेसन कार्यान्वयन गर्छ;
- टेस्ट र एम्बेडेड सत्यापनमा `KvStore` कार्यान्वयन गर्ने स्टोरेज इन्स्ट्यान्स（जस्तै `anydb_mock_kv::spi::ScopedMemKvStore`）सिधै पास गरेर `EngineCtx::from_backend`, `SessionHandle` वा `AnyDbBuilder` सँग सिंगल-कोर वा मल्टिकोर टोपोलोजी निर्माण गर्न सकिन्छ।

मुख्य कन्फिगरेसन प्रतिबन्ध:

- `default_org_timeout` केवल `CREATE ORG` ले टेनेन्ट बनाउँदा प्रयोग हुने डिफल्ट टेम्प्लेट हो; डिफल्ट `0` को अर्थ कुनै सीमा नहुनु हो। सत्रको प्रभावकारी टाइमआउट टेनेन्ट, डेटाबेस, रोल र सत्रका चार तहका गैर-शून्य कन्फिगरेसनमध्ये सबैभन्दा कम मान लिइन्छ।
- `tls_mode` को डिफल्ट मान `TlsMode::Disabled` हो; केवल प्रमाणपत्र जोडी `tls_cert` / `tls_key` कन्फिगर गर्दा TLS स्वतः सक्रिय हुँदैन, `TlsMode::Require` का लागि प्रमाणपत्र र निजी कुञ्जी दुवै एकैसाथ उपलब्ध गराउनुपर्छ।
- `worker_core_cnt` कम्तीमा `1` हुनुपर्छ, र `paging_min` ले `paging_max` भन्दा बढी हुन सक्दैन।
