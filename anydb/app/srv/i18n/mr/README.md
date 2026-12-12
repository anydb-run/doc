# anydbd

`anydbd` हा anydb चा सेवा-डेमन आहे: `N` कार्य-कोरवर PostgreSQL लिसनर बाइंड करतो; स्वतंत्र Infra कोरवर catalog CDC, GC आणि बिलिंग चालते, तसेच Prometheus मॅनेजमेंट एंडपॉइंटही एकत्रित उपलब्ध करून देतो.

हा त्या परिस्थितींसाठी आहे जेथे एकल मशीनवर किंवा कंटेनरमध्ये अनेक-भाडेकरू PostgreSQL-सुसंगत सेवा चालवावी लागते. प्रत्येक कार्य-कोर स्वतःचा `SO_REUSEPORT` लिसनर बाइंड करतो; केंद्रीय शेड्यूलर नसतो; प्रत्येक सत्र केवळ एका कोरशी संबंधित असते.

वास्तविक क्लस्टर सुरू करताना `server::run_topology` वापरले जाते: `anydb::run_topology` हे `N + 1` बाइंडिंग टोपोलॉजी (Infra कोर + कार्य-कोर) तयार करते, प्रत्येक कार्य-कोर स्वतःचा लिसनर बाइंड करतो, आणि पहिला कार्य-कोर मॅनेजमेंट एंडपॉइंटही चालवतो. `--mock` कॉन्फिगरेशन अजूनही सिंगल-थ्रेड `serve` वापरते, जे नियतात्मक चाचण्यांना थेट चालवण्यासाठी आहे.

एकाच वेळी अनेक इंजिन-वैशिष्ट्ये सक्रिय केल्यास, त्याच कार्य-कोरकडे PostgreSQL लिसनर बाइंड करण्या व्यतिरिक्त, `EngineModuleSpi` डिस्क्रिप्टरनुसार उरलेल्या इंजिनांसाठीही डीफॉल्ट पोर्ट बाइंड केले जातात (MariaDB `3306`, Oracle `1521`, Valkey `6379`), सर्व प्रोटोकॉल एकाच `hio` इव्हेंट लूप शेअर करतात. PostgreSQL-बाहेरील इंजिनांच्या प्रोटोकॉल-प्रक्रियेसाठी त्यांच्या स्वतःच्या सेवा क्रेट नंतर जोडले जातात; सध्याची रचना लिसनिंग, कार्य-कोरांची संख्या आणि सुव्यवस्थित बंदी यांचे काम करते.

`pg` वैशिष्ट्य सक्रिय केल्यास Wire सेवा आणि मॅनेजमेंट एंडपॉइंट दोन्ही सक्रिय होतात; केवळ `mariadb`, `oracle` किंवा `valkey` सक्रिय असल्यास `serve` केवळ त्या इंजिनचे डीफॉल्ट पोर्ट बाइंड करतो आणि मॅनेजमेंट एंडपॉइंट उपलब्ध नसते. प्रत्येक एकल-वैशिष्ट्य स्वतंत्रपणे कंपाइल होते आणि अनावश्यक प्रोटोकॉल स्टॅक्स खेचत नाही.

## सानुकूल प्लगइन्स

`ServerApp` डीफॉल्टने सध्याच्या सक्रिय वैशिष्ट्यांसाठी उपलब्ध सर्व अंतर्निहित एक्सटेंशन लोड करते आणि त्यांच्यावर सानुकूल एक्सटेंशनही जोडू शकते. स्टेटलेस प्लगइन्स `with_auto_plugin` द्वारे सुरुवातीला आपोआप इंस्टॉल होतात; `with_plugin` केवळ एक्सटेंशन नोंदवतो आणि `CREATE EXTENSION` ची वाट पाहतो:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "सानुकूल एक्सटेंशनचे उदाहरण")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

`Rc`, `Cell` यांसारखी कोर-अंतर्गत स्थिती जतन करणाऱ्या प्लगइन्ससाठी `with_plugin_factory` किंवा `with_auto_plugin_factory` वापरा; फॅक्टरी क्लोजर कोरांमधून वाहला जातो, प्लगइन इन्स्टन्सला स्वतः `Send` असणे आवश्यक नाही, प्रत्येक कार्य-कोर तो पुन्हा तयार करतो:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

पूर्ण उदाहरणासाठी `examples/custom_plugin.rs` पाहा.

ज्या अंतर्निहित एक्सटेंशनची गरज नाही ती `Cargo.toml` मधून काढून टाकता येतात, आवश्यक इंजिन-वैशिष्ट्ये कायम ठेवून:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

`pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore` यांपैकी जी सक्रिय केली आहेत तीच कंपाइल केली जातात; निष्क्रिय एक्सटेंशन आणि त्यांच्या अवलंबित्वे बाइनरीमध्ये समाविष्ट होत नाहीत.

## बिल्ड आणि रन

```bash
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

`--mock` प्रोसेस-अंतर्गत नियतात्मक क्लस्टर वापरते, विकास आणि एकत्रीकरण चाचण्यांसाठी योग्य आहे. हा पॅरामीटर नसल्यास `--pd-endpoint-li` वाचले जाते; PD द्वारे keyspace विश्लेषण, store शोध आणि वास्तविक TiKV क्लायंट तयार करण्याचे काम होते.

प्रोसेस थांबवण्यासाठी `SIGTERM` किंवा `SIGINT` वापरा: सेवा नवीन कनेक्शन स्वीकारणे बंद करते, निष्क्रिय कनेक्शन `FATAL 57P01` मिळवल्यानंतर बंद होतात; अजून सक्रिय असलेल्या सत्रांना कमाल `--shutdown-grace-ms` इतका वेळ दिला जातो, अवधी संपल्यानंतर अबॉर्शन टोकनद्वारे रोलबॅक करून संसाधने रिकव्हर केली जातात.

`/metrics` मधील `anydb_conn{state="active"|"idle"}` प्रत्येक `ServerStat` मधून घेतले जाते; ते सध्याच्या सत्रांच्या आणि थांबलेल्या कनेक्शनच्या संख्येचा उल्लेख करते, स्टेटमेंट-एक्झिक्यूशन गणना नाही.

## कमांड-लाइन

- `--config <PATH>`: `.nt` कॉन्फिगरेशन फाइल वाचते.
- `--keyspace <NAME>`: API v2 keyspace चे नाव, डीफॉल्ट `anydb`.
- `--keyspace-id <24-BIT>`: keyspace चे स्पष्ट आयडेंटिफायर.
- `--auto-create-keyspace <true|false>`: keyspace नसल्यास PD API v2 द्वारे तयार केले जाते, डीफॉल्टने सक्रिय; स्पष्ट `false` डीफॉल्ट मूल्यावर प्रभावी ठरते.
- `--worker-core-cnt <N>`: SQL कार्य-कोरांची संख्या; या व्यतिरिक्त 1 Infra कोर असतो.
- `--pin-cpu-li <0,2,4>`: CPU बाइंडिंगची स्पष्ट यादी.
- `--default-tenant-timeout <MS>`: `CREATE TENANT` च्या निर्मिती-कालावधीसाठी टेंपलेट, डीफॉल्ट `0` म्हणजे मर्यादा नाही.
- `--tls-mode <disabled|allow|require>`: ट्रान्समिशन सुरक्षा मोड; स्पष्ट `disabled` प्रमाणपत्र-जोडीमुळे `allow` मध्ये बदलले जात नाही.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: सर्व्हर प्रमाणपत्र आणि खाजगी की.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: प्लेन-टेक्स्ट आणि स्वतंत्र TLS लिसनिंग पत्ते; दोन्ही एकत्रितपणे सक्रिय होतात.
- `--admin-listen <ADDR>`: मॅनेजमेंट एंडपॉइंटचा पत्ता, डीफॉल्ट `127.0.0.1:9187`.
- `--pg-port <PORT>`: स्थानिक socket फाईल-नावामधील पोर्ट.
- `--uds-dir <DIR>`: स्थानिक socket डिरेक्टरी; सेट केल्यास `.s.PGSQL.<port>` वरही लिसन केले जाते.
- `--shutdown-grace-ms <MS>`: बंदीसाठीचा सहनशीलता-कालावधी, डीफॉल्ट `30000`.
- `--grpc-compression <none|gzip>` तसेच `--grpc-gzip-level`, `--grpc-compress-min-byte`, `--grpc-max-decode-byte`: TiKV gRPC कंप्रेशन.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms`: AutoID कॅश.
- `--pd-endpoint-li <A,B>`: कॉमा-वटलेले PD पत्ते.
- `--mock`: प्रोसेस-अंतर्गत नियतात्मक क्लस्टर वापरते.

प्राधान्यक्रम निश्चित आहे: कमांड-लाइन > `.nt` फाइल > अंगभूत डीफॉल्ट.

## कॉन्फिगरेशन फाइल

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

`autoid.max_entries` आणि `autoid.max_entry` दोन्ही वापरता येतात आणि ते समतुल्य आहेत.

`default_tenant_timeout` केवळ `CREATE TENANT` मध्ये स्पष्टपणे मर्यादा न दिल्यास वापरल्या जाणाऱ्या निर्मिती-वेळेच्या टेम्प्लेटवर परिणाम करतो; तो रनटाइममधील कठोर वरची मर्यादा नाही.

## प्रशासन बाजू

- `GET /healthz`: तयारी तपासणी; `ok` परत करते.
- `GET /livez`: जिवंतता तपासणी; `ok` परत करते.
- `GET /metrics`: Prometheus मजकूर; यात कनेक्शन संख्या, TSO विलंब, TiKV `slow_score`, CDC विलंब, बिलिंग फ्लश, paging/bucket फॉलबॅक, लॉक रिझोल्यूशन, Region पुनःप्रयत्न आणि प्रतिकृती विलंब यांचा समावेश आहे. कनेक्शन संख्या आणि विनंती संख्या कार्य-कोरच्या रिअल-टाइम काउंटरमधून येतात; विचारणीनंतर त्या लगेच बदलतात.

प्रत्येक प्रशासन कनेक्शन स्वतंत्र टास्कमध्ये हाताळले जाते; विनंती हेडर वाचण्यासाठी टाइमआउट आहे, समवर्ती कनेक्शनच्या संख्येवर मर्यादा आहे, आणि संथ क्लायंट `/metrics`, `/healthz` किंवा `/livez` यांना अडवत नाहीत.

## नेटवर्क आणि कर्नेल

लिसनरमध्ये `SO_REUSEPORT` आणि `TCP_DEFER_ACCEPT` सक्षम केलेले आहेत, तसेच कनेक्शनसाठी keep-alive आणि शक्य तितका `TCP_USER_TIMEOUT` सेट केला आहे. केवळ `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf` यांच्या sysctl स्वयंचलित ट्यूनिंगवर अवलंबून राहून `SO_RCVBUF` क्लॅम्प केला जात नाही, ज्यामुळे रिसीव्ह विंडोचे स्वयंचलित ट्यूनिंग बंद होणे टळते.
