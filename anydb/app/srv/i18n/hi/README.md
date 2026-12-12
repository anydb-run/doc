# anydbd

`anydbd` anydb का सर्विस डेमन है: `N` वर्क कोर पर PostgreSQL लिसनर बाइंड करता है, अलग Infra कोर catalog CDC, GC और बिलिंग संभालता है, और एक साथ Prometheus मैनेजमेंट एंडपॉइंट भी प्रदान करता है।

यह उन परिदृश्यों के लिए है जहाँ एक ही मशीन या कंटेनर में मल्टी-टेनेंट PostgreSQL-संगत सेवाएँ चलाने की ज़रूरत होती है। प्रत्येक वर्क कोर अपने स्वयं के `SO_REUSEPORT` लिसनर से बाइंड होता है, कोई केंद्रीय शेड्यूलर नहीं; प्रत्येक सेशन केवल एक कोर से आसन्न होता है।

वास्तविक क्लस्टर का स्टार्टअप `server::run_topology` के माध्यम से होता है: `anydb::run_topology` द्वारा `N + 1` बाइंडिंग टोपोलॉजी (Infra कोर + वर्क कोर) स्थापित की जाती है, प्रत्येक वर्क कोर अपने लिसनर से बाइंड होता है, और प्रथम वर्क कोर मैनेजमेंट एंडपॉइंट को भी होस्ट करता है। `--mock` कॉन्फ़िगरेशन अब भी सिंगल-थ्रेड `serve` का उपयोग करता है, जो निर्धारिता परीक्षणों को सीधे चलाने के लिए उपयुक्त है।

जब एक साथ कई इंजन सुविधाएँ सक्षम की जाती हैं, तो एक ही वर्क कोर PostgreSQL लिसनर को बाइंड करने के अतिरिक्त, `EngineModuleSpi` डिस्क्रिप्टर के अनुसार अन्य इंजनों के डिफ़ॉल्ट पोर्ट भी बाइंड करता है (MariaDB `3306`, Oracle `1521`, Valkey `6379`), सभी प्रोटोकॉल एक ही `hio` इवेंट लूप साझा करते हैं। गैर-PostgreSQL इंजनों का प्रोटोकॉल हैंडलिंग उनके संबंधित सर्विस क्रेट द्वारा बाद में जोड़ा जाएगा; वर्तमान असेंबली लिसनिंग, वर्क कोर की संख्या और ग्रेसफुल शटडाउन के लिए ज़िम्मेदार है।

`pg` सुविधा Wire सर्विस और मैनेजमेंट एंडपॉइंट दोनों एक साथ सक्षम करती है; केवल `mariadb`, `oracle` या `valkey` सक्षम होने पर, `serve` केवल संबंधित इंजन के डिफ़ॉल्ट पोर्ट को बाइंड करता है, मैनेजमेंट एंडपॉइंट उपलब्ध नहीं होता है। प्रत्येक एकल सुविधा को स्वतंत्र रूप से कंपाइल किया जा सकता है, और वे एक-दूसरे से असंबंधित प्रोटोकॉल स्टैक नहीं खींचती हैं।

## कस्टम प्लगइन

`ServerApp` डिफ़ॉल्ट रूप से वर्तमान सुविधा द्वारा सक्षम किए गए सभी अंतर्निहित एक्सटेंशन लोड करता है, और इनके ऊपर कस्टम एक्सटेंशन भी जोड़े जा सकते हैं। स्टेटलेस प्लगइन्स को `with_auto_plugin` द्वारा स्टार्टअप के समय स्वतः इंस्टॉल किया जाता है, जबकि `with_plugin` केवल एक्सटेंशन रजिस्टर करता है और `CREATE EXTENSION` की प्रतीक्षा करता है:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "कस्टम एक्सटेंशन उदाहरण")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

`Rc`, `Cell` जैसे कोर-आंतरिक स्टेट धारण करने वाले प्लगइन्स के लिए `with_plugin_factory` या `with_auto_plugin_factory` का उपयोग करें; फ़ैक्टरी क्लोज़र को कोरों के बीच पास किया जाता है, प्लगइन इंस्टेंस को स्वयं `Send` की आवश्यकता नहीं होती है, प्रत्येक वर्क कोर इसे पुनः बनाता है:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

पूर्ण उदाहरण `examples/custom_plugin.rs` में देखें।

अनावश्यक अंतर्निहित एक्सटेंशन को `Cargo.toml` में कटौती किया जा सकता है, आवश्यक इंजन सुविधाओं को बनाए रखते हुए:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore` में से जो सक्षम किए जाते हैं, केवल वही बाइनरी में शामिल होते हैं; अक्षम एक्सटेंशन और उनकी निर्भरताएँ बाइनरी में नहीं आतीं।

## बिल्ड और रन

```bash
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

`--mock` इन-प्रोसेस निर्धारित क्लस्टर का उपयोग करता है, जो डेवलपमेंट और इंटीग्रेशन टेस्टिंग के लिए उपयुक्त है। इस पैरामीटर के बिना, `--pd-endpoint-li` पढ़ा जाता है, PD के माध्यम से keyspace पार्स की जाती है, स्टोर की खोज की जाती है और वास्तविक TiKV क्लाइंट स्थापित की जाती है।

प्रोसेस को रोकने के लिए `SIGTERM` या `SIGINT` का उपयोग करें: सर्विस नए कनेक्शन स्वीकार करना बंद कर देती है, निष्क्रिय कनेक्शन `FATAL 57P01` प्राप्त करने के बाद बंद हो जाते हैं; अभी भी सक्रिय सेशन अधिकतम `--shutdown-grace-ms` तक प्रतीक्षा करते हैं, टाइमआउट के बाद एबॉर्शन टोकन के माध्यम से रोलबैक और रिकवरी की जाती है।

`/metrics` का `anydb_conn{state="active"|"idle"}` प्रत्येक `ServerStat` से लिया जाता है और वर्तमान सेशन तथा पार्क्ड कनेक्शन की संख्या दर्शाता है, न कि स्टेटमेंट निष्पादन गणना।

## कमांड लाइन

- `--config <PATH>`: `.nt` कॉन्फ़िगरेशन फ़ाइल पढ़ें।
- `--keyspace <NAME>`: API v2 keyspace का नाम, डिफ़ॉल्ट `anydb`।
- `--keyspace-id <24-BIT>`: स्पष्ट keyspace पहचानकर्ता।
- `--auto-create-keyspace <true|false>`: keyspace अनुपस्थित होने पर PD API v2 के माध्यम से इसे बनाएँ, डिफ़ॉल्ट रूप से सक्षम; स्पष्ट `false` डिफ़ॉल्ट मान को ओवरराइट करता है।
- `--worker-core-cnt <N>`: SQL वर्क कोर की संख्या; इसके अलावा 1 Infra कोर भी होता है।
- `--pin-cpu-li <0,2,4>`: स्पष्ट CPU बाइंडिंग सूची।
- `--default-tenant-timeout <MS>`: `CREATE TENANT` के लिए क्रिएशन पीरियड टेम्पलेट, डिफ़ॉल्ट `0` का अर्थ है कोई सीमा नहीं।
- `--tls-mode <disabled|allow|require>`: ट्रांसमिशन सुरक्षा मोड; स्पष्ट `disabled` को सर्टिफ़िकेट पेयर द्वारा `allow` में नहीं बदला जाएगा।
- `--tls-cert <PATH>` / `--tls-key <PATH>`: सर्वर-साइड सर्टिफ़िकेट और प्राइवेट की।
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: प्लेनटेक्स्ट और स्वतंत्र TLS लिसनिंग पते; दोनों एक साथ लागू होते हैं।
- `--admin-listen <ADDR>`: मैनेजमेंट एंडपॉइंट का पता, डिफ़ॉल्ट `127.0.0.1:9187`।
- `--pg-port <PORT>`: स्थानीय सॉकेट फ़ाइल नाम में पोर्ट।
- `--uds-dir <DIR>`: स्थानीय सॉकेट डायरेक्टरी; सेट करने पर अतिरिक्त रूप से `.s.PGSQL.<port>` पर लिसन किया जाता है।
- `--shutdown-grace-ms <MS>`: शटडाउन ग्रेस पीरियड, डिफ़ॉल्ट `30000`।
- `--grpc-compression <none|gzip>` तथा `--grpc-gzip-level`, `--grpc-compress-min-byte`, `--grpc-max-decode-byte`: TiKV gRPC कंप्रेशन।
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms`: AutoID कैश।
- `--pd-endpoint-li <A,B>`: अल्पविराम से अलग PD पते।
- `--mock`: इन-प्रोसेस निर्धारित क्लस्टर का उपयोग करें।

प्राथमिकता निश्चित रूप से इस क्रम में है: कमांड लाइन > `.nt` फ़ाइल > अंतर्निहित डिफ़ॉल्ट।

## कॉन्फ़िगरेशन फ़ाइल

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

`autoid.max_entries` और `autoid.max_entry` दोनों उपलब्ध हैं, और दोनों समतुल्य हैं।

`default_tenant_timeout` केवल `CREATE TENANT` में स्पष्ट रूप से सीमा निर्दिष्ट न किए जाने पर बनाए जाने वाले टेम्पलेट को प्रभावित करता है; यह रनटाइम की कोई कठोर ऊपरी सीमा नहीं है।

## प्रबंधन इंटरफ़ेस

- `GET /healthz`: तैयारी जाँच, जो `ok` लौटाती है।
- `GET /livez`: जीवितता जाँच, जो `ok` लौटाती है।
- `GET /metrics`: Prometheus टेक्स्ट, जिसमें कनेक्शन संख्या, TSO विलंबता, TiKV `slow_score`, CDC विलंबता, बिलिंग फ़्लशिंग, paging/bucket रोलबैक, लॉक पार्सिंग, Region पुनःप्रयास और प्रतिकृति विलंबता शामिल हैं। कनेक्शन संख्या और अनुरोध गणना वर्कर कोर के वास्तविक समय के काउंटरों से आती हैं, और पूछताछ के तुरंत बाद बदल जाती हैं।

प्रत्येक प्रबंधन इंटरफ़ेस कनेक्शन को एक अलग टास्क में संसाधित किया जाता है। हेडर पढ़ने के अनुरोधों की समय-सीमा होती है और समवर्ती कनेक्शनों की एक ऊपरी सीमा होती है। धीमे क्लाइंट `/metrics`, `/healthz` या `/livez` को ब्लॉक नहीं करेंगे।

## नेटवर्क और कर्नेल

लिसनर `SO_REUSEPORT` और `TCP_DEFER_ACCEPT` को सक्षम करता है, और कनेक्शनों के लिए keep-alive तथा प्रयास-पूर्ण `TCP_USER_TIMEOUT` सेट करता है। यह केवल `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf` sysctl के स्वचालित ट्यूनिंग पर निर्भर करता है, `SO_RCVBUF` को सीमित नहीं करता, ताकि रिसीव विंडो का स्वचालित ट्यूनिंग बंद न हो।
