# anydb_cli

`anydb` हा anydb चा एकसमान कमांड-लाइन प्रवेशबिंदू आहे: हा केवळ Rust मध्ये कार्यान्वित PostgreSQL v3 इंटरॅक्टिव्ह क्लायंट नसून, टेनंट, डेटाबेस, रोल, रेप्लिकेशन आणि बिलिंगसाठीचे सर्वसमावेशक संचालन-रखरखाव साधनही आहे. बाइनरीचे नाव `anydb` आणि crate चे नाव `anydb_cli` आहे. मुद्दाम `app/embed` वर अवलंबून न राहिल्यामुळे, हा एम्बेडेड इंजिनसह समांतरपणे बिल्ड करता येतो.

प्रोटोकॉल स्तर थेट [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net) मधील फ्रेमिंग आणि TLS ट्रान्समिशन, तसेच [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto) मधील स्टार्टअप पॅकेट, SCRAM-SHA-256, `RowDescription` आणि `DataRow` कोडिंग-डिकोडिंग पुनर्वापर करतो. keyspace आणि निरीक्षण कमांड्ससाठी PD HTTP API v2 वापरले जाते; त्यासाठी TiKV क्लायंट रनटाइम सुरू करण्याची आवश्यकता नसते.

## वैशिष्ट्ये

- एका-कोर `hio` रनटाइममध्ये कनेक्शन, TLS आणि PD HTTP विनंत्या सर्व सध्याच्या कोरवरच पूर्ण होतात; थ्रेड्समध्ये सामायिक स्थिती नसते.
- `clap_args` कमांड-लाइन पार्सिंग सांभाळतो आणि स्वयंचलित `--version` / `--help` सपोर्ट करतो; प्रत्येक सबकमांडसाठी स्वतंत्र मदतपृष्ठ उपलब्ध आहे.
- `serde_nt` NestedText कॉन्फिगरेशन वाचतो; प्राधान्यक्रम निश्चितपणे कमांड-लाइन > पर्यावरण चल > `.nt` > डीफॉल्ट मूल्य असा असतो.
- प्रमाणीकरणासाठी cleartext, MD5 आणि SCRAM-SHA-256 (RFC 5802 / 7677) सपोर्ट केले आहेत.
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` आणि `--no-tls` यांनी ट्रान्समिशन सुरक्षितता नियंत्रित केली जाते; `--no-tls` ला सर्वाधिक प्राधान्य असते.
- परिणाम सुसंगतपणे अलाइन केलेल्या टेबल, CSV किंवा JSON स्वरूपात आउटपुट केले जातात; JSON मध्ये पूर्णांक, फ्लोट आणि बूलियन मूल्यांचा मूळ प्रकार जतन केला जातो, तर बाकीचे मूल्ये स्ट्रिंग म्हणून आउटपुट केली जातात.
- सर्व्हरकडून `42501` परत आल्यास, प्रक्रिया नॉन-झिरो एक्झिट कोडसह बंद होते आणि कार्यवाही करण्यायोग्य HINT प्रिंट केली जाते.

## बिल्डिंग आणि रनिंग

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

थेट पुढीलप्रमाणेही चालवता येते:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## जागतिक पर्याय

| पर्याय | विवरण |
| --- | --- |
| `--host <HOST>` | PostgreSQL / anydbd चा पत्ता; डीफॉल्ट `127.0.0.1` |
| `--port <PORT>` | पोर्ट; डीफॉल्ट `5432` |
| `--user <USER>` | लॉगइन रोल; `role@tenant` अशी लिहिता येते |
| `--password <PASSWORD>` | पासवर्ड; दिला नसल्यास `PGPASSWORD` वाचला जातो |
| `--database <DATABASE>` | लक्ष्य डेटाबेस |
| `--tenant <TENANT>` | सत्राचा टेनंट; `role@tenant` मधील टेनंटपेक्षा प्राधान्यक्रमात वर |
| `--keyspace-prefix <PREFIX>` | API v2 keyspace प्रीफिक्स; डीफॉल्ट `anydb` |
| `--pd <PD>` | PD HTTP पत्ता; डीफॉल्ट `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | सक्तीने क्लेअरटेक्स वापरा; `sslmode` दुर्लक्षित करा |
| `--format <FORMAT>` | `table`, `json`, `csv`; डीफॉल्ट `table` |
| `--config <PATH>` | `.nt` कॉन्फिगरेशन फाइल वाचा |

स्पष्टपणे दिलेला `--keyspace-prefix` स्टार्टअप पॅरामीटर `keyspace` म्हणून anydbd ला पाठवला जातो आणि त्याच वेळी `keyspace` / `doctor` सबकमांड्सना PD API v2 वर प्रवेश देतो.

लॉगइन रूटिंग `pg/server` शी सुसंगत आहे:

1. `--tenant` स्टार्टअप पॅरामीटर `tenant` आणि `options=-c tenant=...` वापरून पाठवला जातो.
2. `--user role@tenant` हे संयुक्त रोलनाव थेट सर्व्हरकडे विश्लेषणासाठी पाठवते.
3. TLS SNI साठी `--host` वापरला जातो; `<tenant>.domain` या नियमानुसार सर्टिफिकेट ओव्हरराइट केल्यास, सर्व्हर सर्वात डाव्या टॅगवरून टेनंट निर्धारित करतो.

## कॉन्फिगरेशन फाइल

NestedText कॉन्फिगरेशनचे उदाहरण:

```nt
host: db.internal
port: 5432
user: postgres
password: secret
database: postgres
tenant: acme
keyspace_prefix: anydb
pd: 127.0.0.1:2379
sslmode: prefer
format: json
default_tenant_timeout: 5s
```

`default_tenant_timeout` केवळ `tenant create` / `tenant set-timeout` मध्ये कोणताही टाइमआउट पॅरामीटर स्पष्टपणे दिला नसल्यास `statement_timeout` चा पर्यायी मूल्य म्हणून वापरला जातो. CLI कोणताही जागतिक कठोर मर्यादा लागू करत नाही; अंतिम मर्यादा टेनंट, डेटाबेस, रोल आणि सत्र अशा चार स्तरांमधील शून्येतर मूल्यांपैकी किमान मूल्य घेऊन निर्धारित केली जाते.

## सबकमांड्स

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` अनेकदा वापरता येतो. इंटरॅक्टिव्ह मोडमध्ये `;` ने स्टेटमेंट समाप्त केले जाते आणि `\q`, `quit` किंवा `exit` ने बाहेर पडता येते. `RowDescription` आणि `DataRow` थेट प्रोटोकॉल स्तरावरून पार्स केले जातात; टेबल मोडमध्ये कॉलमची रुंदी मोजण्यासाठी रो कलेक्ट केले जातात. CSV / JSON साठीही हेच सपोर्ट केले आहे.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` डीफॉल्टनुसार केवळ लोड करतो; तो उपलब्ध नसल्यास `--auto-create` जोडल्यास `POST /pd/api/v2/keyspaces` कॉल केला जातो. स्थिती `ENABLED` नसल्यास `state` नॉन-झिरो एक्झिट कोड परत करतो.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` सध्याच्या सत्रात `SET anydb.tenant` चालवतो; प्रक्रिया बंद झाल्यानंतर हे सेटिंग राहणार नाही. पुढील कमांड्ससाठी `--tenant acme` स्पष्टपणे द्या.

टाइमआउट पॅरामीटरमध्ये `ms`, `s`, `m`, `h` आणि `d` सफिक्से सपोर्ट केलेली आहेत; त्यांच्या आधारे `CREATE TENANT ... WITH (...)` किंवा `ALTER TENANT ... SET (...)` तयार केले जाते.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

`SET` ने सध्याच्या टेनंटची मर्यादा ओलांडल्यास किंवा टेनंटमधील मर्यादा `0` केल्यास, सर्व्हर `42501` परत करतो; CLI ते जसेचे प्रदर्शित करून मूल्य कमी करण्याचा किंवा `TenantAdmin` संपर्क करण्याचा सल्ला देते. `RESET` केल्यास अधःस्तर पुन्हा टेनंटची मर्यादा इन्हेरिट करतो.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

रोल्स `SYS_META_ROLE` (भौतिक टेबल 14) मध्ये संग्रहित केले जातात आणि टेनंटनुसार वेगळे केलेले असतात; समान नावाचे रोल इतर टेनंटमध्ये दिसत नाहीत. `--conn-limit` आणि टाइमआउटच्या मर्यादाही टेनंटच्या विहित सीमेअंतर्गत असतात.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` हे `ORDER BY <pk>` नुसार keyset पेजिंग करते (`WHERE (pk...) > (last_pk...)`), प्रत्येक रांगेचा प्रवाहीपणे 256-बिट निश्चित XOF हॅश (`ihash`) काढते आणि स्मृती वापर O(1) राखते. प्रत्येक ब्लॉकमधील रांगांची संख्या आणि हॅश तुलना केले जातात; पहिल्या विसंगतीच्या ठिकाणी तपासलेल्या रांगांची संख्या प्रदर्शित करून शून्येतर निष्क्रमण कोड परत केला जातो. `--sslmode` / `--no-tls` दोन्ही टोकांवर एकत्रितपणे लागू होतात.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

केवळ-वाचन विचारणा `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` आणि `pg_billing_usage_daily`. `export` करताना जागतिक स्वरूप `table` असल्यास स्वयंचलितपणे CSV वापरले जाते; JSON निर्यात करण्यासाठी `--format json` वापरता येते.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

क्रमाने PD आवृत्ती, API v2 keyspace ची स्थिती, Region ची संख्या, Store सूची (`slow_score` सह, जर PD ते उपलब्ध करून देत असेल) आणि PostgreSQL पोर्टवरील प्लेन-टेक्स्ट कनेक्टिव्हिटी व `SSLRequest` प्रतिसाद तपासले जातात. PD, TiKV (Region ची संख्या किंवा Store ची स्थिती) किंवा PostgreSQL चा शोध अयशस्वी झाल्यास, तसेच keyspace अनुपस्थित किंवा निष्क्रिय असल्यास, Store ऑफलाइन असल्यास, टम्बस्टोन असल्यास किंवा `slow_score` 1 पेक्षा जास्त असल्यास शून्येतर निष्क्रमण कोड परत केला जातो; तथापि निदानाचा संपूर्ण निष्कर्ष तरी प्रदर्शित केला जातो.

## TLS संदर्भातील माहिती

- `disable`: केवळ प्लेन-टेक्स्ट `StartupMessage` पाठवते.
- `allow`: प्रथम प्लेन-टेक्स्ट `StartupMessage` पाठवते; सर्व्हरने नकार दिल्यास (उदा. `28000`) पुन्हा कनेक्ट होऊन `SSLRequest` द्वारे TLS मध्ये अपग्रेड केले जाते. हे libpq सारखेच आहे.
- `prefer`: प्रथम `SSLRequest` पाठवते; सर्व्हरने स्वीकारल्यास TLS मध्ये अपग्रेड केले जाते, तर नकार दिल्यास किंवा हँडशेक अयशस्वी झाल्यास प्लेन-टेक्स्टवर माघार घेतली जाते.
- `require`: TLS मध्ये अपग्रेड होणे अनिवार्य आहे, परंतु प्रमाणपत्रांची पडताळणी केली जात नाही (हा अर्थ libpq सारखाच आहे).
- `verify-ca`: प्रमाणपत्रांची साखळी तपासते, परंतु होस्टनावाची तपासणी करत नाही; `verify-full`: प्रमाणपत्रांची साखळी आणि होस्टनाव दोन्ही तपासते. मूळ प्रमाणपत्रासाठी प्राधान्याने `SSL_CERT_FILE` वापरले जाते; ते उपलब्ध नसल्यास Debian, RHEL, Alpine इत्यादींमधील सामान्य सिस्टम बंडलचे क्रमाने शोध घेतला जातो आणि शेवटी `SSL_CERT_DIR` डायरेक्टरीवर माघार घेतली जाते.

## ज्ञात मर्यादा

- `repl slot-status` हे `pg_replication_slots` मधील मूळ LSN प्रदर्शित करते; `pgoutput` चा एंड-टू-एंड विलंब आणि TiKV चा `ResolvedTs` पाहण्यासाठी TiKV/CDC रनटाइमशी थेट कनेक्शन आवश्यक असते, परंतु हे CLI तसे कनेक्शन स्थापित करत नाही.
- `doctor` हे PD, keyspace, Region ची एकूण संख्या, Store ची आरोग्यस्थिती (PD द्वारे उपलब्ध करून दिलेला `slow_score` सह) तसेच PG पोर्टची कनेक्टिव्हिटी दर्शवते; प्रत्येक टेबलचे Region वितरण आणि हॉटस्पॉट जाणून घेण्यासाठी अतिरिक्त PD सांख्यिकी इंटरफेस आवश्यक आहे.

## चाचणी

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

चाचणीचा व्याप्ती:

- `clap_args` विश्लेषण, `serde_nt` कॉन्फिगरेशनचे प्राधान्यक्रम, `--sslmode` / `--no-tls` आणि `role@tenant` लक्ष्याचे स्वरूपीकरण.
- SQL निर्मिती, अवधी विश्लेषण, JSON/CSV स्वरूपीकरण आणि हॅश-ब्लॉकिंग लॉजिक.
- `pg/net` लिसनर वापरून उभारलेला हलका mock PG Wire प्रतिसादक: क्लेरटेक्स्ट आणि SCRAM-SHA-256 प्रमाणीकरण, `shell -c`, `billing current`, `tenant create` DDL चे मूळ स्वरूपात तपासणी, तसेच `42501` पासथ्रू.
- `sslmode=allow` मध्ये प्लेन-टेक्स्ट `28000` द्वारे नाकारल्यानंतर पुन्हा कनेक्ट होऊन TLS मध्ये अपग्रेड केले जाते; `hash_page` मध्ये त्रुटी आल्यानंतरही कनेक्शन पुनर्वापर करता येते.
- PD आणि PG एंडपॉइंट्सचे अनुकरण करून ऑफलाइन किंवा उच्च-भाराचे Store, अनुपस्थित Region संख्या आणि अनिवार्य TLS नकारल्यास `doctor` शून्येतर निष्क्रमण कोड परत देते हे सत्यापित केले जाते.
