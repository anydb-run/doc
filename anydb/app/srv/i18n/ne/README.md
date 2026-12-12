# anydbd

`anydbd` भनेको anydb को सेवा डिमन हो: यसले `N` वटा कार्य कोरमा PostgreSQL लिसनर बाइन्ड गर्छ, स्वतन्त्र Infra कोरले catalog CDC, GC र बिलिङ सञ्चालन गर्छ, र एकैसाथ Prometheus म्यानेजमेन्ट एन्डपोइन्ट पनि उपलब्ध गराउँछ।

यो एउटै मेसिन वा कन्टेनरभित्र धेरै-टेनेन्ट PostgreSQL-सङ्गत सेवा चलाउनुपर्ने परिदृश्यका लागि हो। प्रत्येक कार्य कोरले आफ्नै `SO_REUSEPORT` लिसनर बाइन्ड गर्छ, केन्द्रीय स्किड्युलर हुँदैन; प्रत्येक सत्र केवल एउटा कोरसँग सम्बन्धित हुन्छ।

वास्तविक क्लस्टर सुरु गर्दा `server::run_topology` चल्छ: `anydb::run_topology` ले `N + 1` बाइन्डिङ टोपोलोजी (Infra कोर + कार्य कोर) स्थापना गर्छ, प्रत्येक कार्य कोरले आफ्नो लिसनर बाइन्ड गर्छ र पहिलो कार्य कोरले म्यानेजमेन्ट एन्डपोइन्ट पनि सम्हाल्छ। `--mock` कन्फिगरेसनले अझै एकल-थ्रेड `serve` चलाउँछ, जसले निर्धारित परीक्षणलाई सिधै सञ्चालन गर्न सक्षम बनाउँछ।

एकैसाथ धेरै इन्जिन सुविधा सक्रिय गर्दा, एउटै कार्य कोरले PostgreSQL लिसनर बाइन्ड गर्नुका अतिरिक्त `EngineModuleSpi` डिस्क्रिप्टरअनुसार बाँकी इन्जिनका लागि डिफल्ट पोर्ट पनि बाइन्ड गर्छ (MariaDB `3306`, Oracle `1521`, Valkey `6379`), र सबै प्रोटोकलले एउटै `hio` इभेन्ट लूप साझा गर्छन्। PostgreSQL-बाहिरका इन्जिनका प्रोटोकल ह्यान्डलिङ पछि तिनका आफ्नै सेवा crate ले जोडिनेछन्; हालको असेम्बलीले लिसनिङ, कार्य कोरको सङ्ख्या र सुव्यवस्थित शटडाउन सम्हाल्छ।

`pg` सुविधा सक्रिय गर्दा Wire सेवा र म्यानेजमेन्ट एन्डपोइन्ट दुवै सक्रिय हुन्छन्; केवल `mariadb`, `oracle` वा `valkey` सक्रिय गर्दा `serve` ले सम्बन्धित इन्जिनको डिफल्ट पोर्ट मात्र बाइन्ड गर्छ र म्यानेजमेन्ट एन्डपोइन्ट उपलब्ध हुँदैन। प्रत्येक एकल-सुविधा स्वतन्त्र रूपमा कम्पाइल गर्न सकिन्छ र यसले असम्बन्धित प्रोटोकल स्ट्याक समावेश गर्दैन।

## कस्टम प्लगइन

`ServerApp` ले डिफल्ट रूपमा हाल सक्रिय सुविधामा सामेल सबै इन्टिग्रेटेड एक्सटेन्सन लोड गर्छ र तिनमाथि कस्टम एक्सटेन्सन थप्न सकिन्छ। स्टेटलेस प्लगइनलाई `with_auto_plugin` ले स्टार्टअपमा स्वचालित रूपमा इन्स्टल गर्छ, जबकि `with_plugin` ले केवल एक्सटेन्सन दर्ता गरेर `CREATE EXTENSION` को प्रतीक्षा गर्छ:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "कस्टम एक्सटेन्सन उदाहरण")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

`Rc`, `Cell` जस्ता कोर-आन्तरिक अवस्था राख्ने प्लगइनका लागि `with_plugin_factory` वा `with_auto_plugin_factory` प्रयोग गरिन्छ। फ्याक्टरी क्लोजरलाई कोरहरूबीच पार गरिन्छ र प्लगइन इन्स्टान्सलाई `Send` हुनु आवश्यक हुँदैन; यसलाई प्रत्येक कार्य कोरले पुनः निर्माण गर्छ:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

पूर्ण उदाहरण `examples/custom_plugin.rs` मा हेर्नुहोस्।

आवश्यक नभएका इन्टिग्रेटेड एक्सटेन्सनलाई `Cargo.toml` बाट हटाउन सकिन्छ, जबकि आवश्यक इन्जिन सुविधाहरू कायम राख्न सकिन्छ:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector` र `hstore` मध्ये जुन-जुन सक्रिय गरिन्छ, तिनै कम्पाइल गरेर समावेश हुन्छन्; सक्रिय नगरिएका एक्सटेन्सन र तिनका निर्भरता बाइनरीमा समावेश हुँदैनन्।

## निर्माण र सञ्चालन

```bash
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

`--mock` ले प्रोसेस-आन्तरिक निर्धारित क्लस्टर प्रयोग गर्छ, जुन विकास र इन्टिग्रेसन परीक्षणका लागि उपयुक्त छ। यो प्यारामिटर नदिइएको अवस्थामा `--pd-endpoint-li` पढिन्छ, जसले PD मार्फत keyspace विश्लेषण गर्छ, store पत्ता लगाउँछ र वास्तविक TiKV क्लाइन्ट स्थापना गर्छ।

प्रोसेस बन्द गर्न `SIGTERM` वा `SIGINT` प्रयोग गर्नुहोस्: सेवाले नयाँ कनेक्सन लिन छोड्छ, निष्क्रिय कनेक्सनले `FATAL 57P01` पाएपछि बन्द हुन्छन्; अझै सक्रिय सत्रले अधिकतम `--shutdown-grace-ms` समयसम्म प्रतीक्षा गर्छ, र समयसीमा पार भएपछि एबोर्ट टोकनमार्फत रोलब्याक गरी संसाधन पुनःप्राप्त गरिन्छ।

`/metrics` को `anydb_conn{state="active"|"idle"}` प्रत्येक `ServerStat` बाट लिइन्छ र यसले हालका सत्र तथा रोकिएका कनेक्सनको सङ्ख्या जनाउँछ, कथन निष्पादनको सङ्ख्या होइन।

## कमान्ड-लाइन

- `--config <PATH>`: `.nt` कन्फिगरेसन फाइल पढ्छ।
- `--keyspace <NAME>`: API v2 keyspace को नाम, डिफल्ट `anydb`।
- `--keyspace-id <24-BIT>`: स्पष्ट keyspace पहिचानकर्ता।
- `--auto-create-keyspace <true|false>`: keyspace अनुपस्थित भएमा PD API v2 मार्फत सिर्जना गरिन्छ, डिफल्ट रूपमा सक्रिय; स्पष्ट `false` ले डिफल्ट मानलाई ओभरराइट गर्छ।
- `--worker-core-cnt <N>`: SQL कार्य कोरको सङ्ख्या; यसका अतिरिक्त 1 वटा Infra कोर हुन्छ।
- `--pin-cpu-li <0,2,4>`: स्पष्ट CPU बाइन्डिङ सूची।
- `--default-tenant-timeout <MS>`: `CREATE TENANT` को सिर्जना अवधिका लागि टेम्प्लेट, डिफल्ट `0` को अर्थ सीमा नहुनु हो।
- `--tls-mode <disabled|allow|require>`: ट्रान्समिसन सुरक्षा मोड; स्पष्ट `disabled` लाई सर्टिफिकेट जोडीले `allow` मा परिवर्तन गर्दैन।
- `--tls-cert <PATH>` / `--tls-key <PATH>`: सर्भरको सर्टिफिकेट र निजी कुञ्जी।
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: प्लेन-टेक्स्ट र स्वतन्त्र TLS लिसनिङ ठेगाना; दुवै एकैसाथ प्रभावकारी हुन्छन्।
- `--admin-listen <ADDR>`: म्यानेजमेन्ट एन्डपोइन्टको ठेगाना, डिफल्ट `127.0.0.1:9187`।
- `--pg-port <PORT>`: स्थानीय सोकेट फाइल नाममा प्रयोग हुने पोर्ट।
- `--uds-dir <DIR>`: स्थानीय सोकेट डाइरेक्टरी; सेट गरिएपछि `.s.PGSQL.<port>` पनि लिसन गरिन्छ।
- `--shutdown-grace-ms <MS>`: शटडाउनका लागि दिइने म्याद, डिफल्ट `30000`।
- `--grpc-compression <none|gzip>` साथै `--grpc-gzip-level`, `--grpc-compress-min-byte` र `--grpc-max-decode-byte`: TiKV gRPC कम्प्रेसन।
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms`: AutoID क्यास।
- `--pd-endpoint-li <A,B>`: अल्पविरामले छुट्याइएका PD ठेगानाहरू।
- `--mock`: प्रोसेस-आन्तरिक निर्धारित क्लस्टर प्रयोग गर्छ।

प्राथमिकता स्थिर छ: कमान्ड-लाइन > `.nt` फाइल > आंतरिक डिफल्ट।

## कन्फिगरेसन फाइल

```nt
keyspace: anydb
worker_core_cnt: 2
pin_cpu_li: 0, 2
plain_listen: 0.0.0.0:5432
admin_listen: 127.0.0.1:9187
default_tenant_timeout: 0
tls_mode: disabled
tikv:
  pd_endpoint_li:
  grpc_compression: none
  grpc_gzip_level: 2
  grpc_compress_min_byte: 1024
  grpc_max_decode_byte: 67108864
autoid:
  max_entries: 65536
  min_step: 8
  max_step: 32768
  max_step_i32: 4096
  ttl_ms: 60000
usage:
  flush_interval_ms: 1000
  hourly_retention_day: 90
  daily_retention_month: 24
```

`autoid.max_entries` र `autoid.max_entry` दुवै प्रयोग गर्न सकिन्छ, दुवै समतुल्य छन्।

`default_tenant_timeout` ले `CREATE TENANT` मा स्पष्ट सीमा नदिइएको अवस्थामा सिर्जना-कालीन टेम्प्लेटलाई मात्र प्रभाव पार्छ; यो रनटाइमको कडा माथिल्लो सीमा होइन।

## प्रबन्धन अन्तरफलक

- `GET /healthz`: तयारी जाँच, `ok` फिर्ता गर्छ।
- `GET /livez`: जीवित-रहेको जाँच, `ok` फिर्ता गर्छ।
- `GET /metrics`: Prometheus टेक्स्ट, जसमा कनेक्सन सङ्ख्या, TSO विलम्बता, TiKV `slow_score`, CDC विलम्बता, बिलिङ फ्लस, paging/bucket रोलब्याक, लक पार्सिङ, Region पुनःप्रयास र प्रतिलिपि विलम्बता समावेश छ। कनेक्सन सङ्ख्या र अनुरोध गणना कार्य-कोरका रियल-टाइम काउन्टरबाट आउँछन्, क्वेरी गरेपछि तुरुन्तै परिवर्तन हुन्छन्।

प्रत्येक प्रबन्धन कनेक्सनलाई छुट्टै टास्कमा प्रशोधन गरिन्छ, हेडर पढ्ने अनुरोधको टाइमआउट छ र समवर्ती कनेक्सनमा सीमा छ; ढिला क्लाइन्टले `/metrics`, `/healthz` वा `/livez` लाई ब्लक गर्दैनन्।

## नेटवर्क र कर्नेल

लिसनरले `SO_REUSEPORT` र `TCP_DEFER_ACCEPT` सक्रिय गर्छ र कनेक्सनका लागि keep-alive तथा यथासम्भव `TCP_USER_TIMEOUT` सेट गर्छ। यो केवल `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf` का sysctl स्वचालित ट्युनिङमा निर्भर हुन्छ, `SO_RCVBUF` लाई सीमित गर्दैन र रिसिभ विन्डो स्वचालित ट्युनिङ बन्द हुनबाट जोगाउँछ।
